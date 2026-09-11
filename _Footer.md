import re
import string

from mmengine.config import read_base

from ais_bench.benchmark.models import VLLMCustomAPIChat
from ais_bench.benchmark.partitioners import NaivePartitioner
from ais_bench.benchmark.runners.local import LocalRunner
from ais_bench.benchmark.tasks import OpenICLApiInferTask
from ais_bench.benchmark.openicl.icl_prompt_template import PromptTemplate
from ais_bench.benchmark.openicl.icl_retriever import ZeroRetriever
from ais_bench.benchmark.openicl.icl_inferencer import GenInferencer
from ais_bench.benchmark.datasets import CustomDataset
from ais_bench.benchmark.openicl.icl_evaluator import BaseEvaluator
from ais_bench.benchmark.openicl.icl_evaluator import AccEvaluator

with read_base():
    from ais_bench.benchmark.configs.summarizers.example import summarizer
    from ais_bench.benchmark.configs.models.vllm_api.vllm_api_general_chat import models as vllm_api_general_chat


class RougeEvaluator(BaseEvaluator):

    def __init__(self, rouge_types=('rouge1', 'rouge2', 'rougeL')):
        from rouge_score import rouge_scorer
        self.scorer = rouge_scorer.RougeScorer(list(rouge_types), use_stemmer=True)
        self.rouge_types = list(rouge_types)

    def score(self, predictions, references, **kwargs):
        totals = {r: 0.0 for r in self.rouge_types}
        for pred, ref in zip(predictions, references):
            s = self.scorer.score(str(ref), str(pred))
            for r in self.rouge_types:
                totals[r] += s[r].fmeasure
        n = max(len(predictions), 1)
        result = {r: 100.0 * totals[r] / n for r in self.rouge_types}
        result['score'] = result['rougeL']
        return result


class AliasMatchEvaluator(BaseEvaluator):

    @staticmethod
    def normalize(s):
        s = str(s).lower()
        s = ''.join(ch for ch in s if ch not in set(string.punctuation))
        s = re.sub(r'\b(a|an|the)\b', ' ', s)
        return ' '.join(s.split())

    def score(self, predictions, references, **kwargs):
        correct = 0
        for pred, ref in zip(predictions, references):
            aliases = ref if isinstance(ref, list) else [ref]
            norm_aliases = {self.normalize(a) for a in aliases} - {''}
            p = self.normalize(pred)
            if p in norm_aliases or any(a in p for a in norm_aliases):
                correct += 1
        return {'accuracy': 100.0 * correct / max(len(predictions), 1)}

_gen_infer = dict(retriever=dict(type=ZeroRetriever), inferencer=dict(type=GenInferencer))

datasets = [
    dict(
        abbr='govreport',
        type=CustomDataset,
        path='/workspace/datasets/govreport_flat.jsonl',
        reader_cfg=dict(input_columns=['report'], output_column='summary'),
        infer_cfg=dict(
            prompt_template=dict(
                type=PromptTemplate,
                template=dict(round=[dict(
                    role='HUMAN',
                    prompt='Please write a concise summary of the following government report.\n\n{report}\n\nSummary:')])),
            **_gen_infer,
        ),
        eval_cfg=dict(evaluator=dict(type=RougeEvaluator), pred_role='BOT'),
    ),
    dict(
        abbr='multinews',
        type=CustomDataset,
        path='/workspace/datasets/multinews_flat.jsonl',
        reader_cfg=dict(input_columns=['document'], output_column='summary'),
        infer_cfg=dict(
            prompt_template=dict(
                type=PromptTemplate,
                template=dict(round=[dict(
                    role='HUMAN',
                    prompt='Please summarize the following news articles into one paragraph.\n\n{document}\n\nSummary:')])),
            **_gen_infer,
        ),
        eval_cfg=dict(evaluator=dict(type=RougeEvaluator), pred_role='BOT'),
    ),
    dict(
        abbr='triviaqa',
        type=CustomDataset,
        path='/workspace/datasets/triviaqa_flat.jsonl',
        reader_cfg=dict(input_columns=['question'], output_column='aliases'),
        infer_cfg=dict(
            prompt_template=dict(
                type=PromptTemplate,
                template=dict(round=[dict(
                    role='HUMAN',
                    prompt='Answer the following question. Only give me the answer and do not output any other words.\n\nQuestion: {question}\nAnswer:')])),
            **_gen_infer,
        ),
        eval_cfg=dict(evaluator=dict(type=AliasMatchEvaluator), pred_role='BOT'),
    ),
    
    dict(
        abbr='hitqa',
        type=CustomDataset,
        path='/workspace/datasets/hotpotqa_flat.jsonl',
        reader_cfg=dict(
            input_columns=['question', 'context'],
            output_column='answer',
        ),
        infer_cfg=dict(
            prompt_template=dict(
                type=PromptTemplate,
                template=dict(
                    round=[
                        dict(
                            role='HUMAN',
                            prompt=(
                                'Answer the question based on the given passages. '
                                'Only give me the answer and do not output any other words.\n\n'
                                'Passages:\n{context}\n\n'
                                'Question: {question}\nAnswer:'
                            ),
                        ),
                    ],
                ),
            ),
            retriever=dict(type=ZeroRetriever),
            inferencer=dict(type=GenInferencer),
        ),
        eval_cfg=dict(
            evaluator=dict(type=AccEvaluator),
            pred_role='BOT',
        ),
    )
]

models = vllm_api_general_chat

infer = dict(
    partitioner=dict(type=NaivePartitioner),
    runner=dict(
        type=LocalRunner,
        max_num_workers=4,
        task=dict(type=OpenICLApiInferTask),
    ),
)

work_dir = 'outputs/summ_qa_qwen3_27b/'