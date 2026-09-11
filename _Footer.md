# AISBench 精度评测配置: govreport / multinews / triviaqa x Qwen3.8-27B
# 依赖: pip install rouge-score
# 运行: ais_bench summ_qa_qwen3_27b.py --debug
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
# 若上一行导入失败, 改用:
# from ais_bench.benchmark.openicl.icl_evaluator.icl_base_evaluator import BaseEvaluator

with read_base():
    from ais_bench.benchmark.configs.summarizers.example import summarizer


class RougeEvaluator(BaseEvaluator):
    """摘要任务 ROUGE 评测 (rouge1/rouge2/rougeL F1, 单位: 分)."""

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
    """TriviaQA 别名匹配: 归一化后与任一变体匹配即判对."""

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
    # ---------- GovReport: 长报告摘要 ----------
    dict(
        abbr='govreport',
        type=CustomDataset,
        path='./govreport_flat.jsonl',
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
    # ---------- MultiNews: 多文档摘要 ----------
    dict(
        abbr='multinews',
        type=CustomDataset,
        path='./multinews_flat.jsonl',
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
    # ---------- TriviaQA: 闭卷问答 ----------
    dict(
        abbr='triviaqa',
        type=CustomDataset,
        path='./triviaqa_flat.jsonl',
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
]

models = [
    dict(
        attr='service',
        type=VLLMCustomAPIChat,
        abbr='qwen3-8-27b-vllm-chat',
        path='/models/Qwen3.8-27B',      # 权重路径(tokenizer用), 改成实际路径
        model='qwen3-27b',               # 与 vllm serve 的 --served-model-name 一致
        request_rate=0,
        retry=2,
        host_ip='127.0.0.1',
        host_port=8080,
        max_out_len=512,
        batch_size=16,
        generation_kwargs=dict(temperature=0, top_p=1.0),
    )
]

infer = dict(
    partitioner=dict(type=NaivePartitioner),
    runner=dict(
        type=LocalRunner,
        max_num_workers=4,
        task=dict(type=OpenICLApiInferTask),
    ),
)

work_dir = 'outputs/summ_qa_qwen3_27b/'


"""预处理 govreport / multinews / triviaqa 三个 jsonl 数据集。

输出:
  govreport_flat.jsonl  : report / summary
  multinews_flat.jsonl  : document / summary   (已展开 NEWLINE_CHAR, 按 ||||| 拆分为多文档)
  triviaqa_flat.jsonl   : question / aliases   (别名列表, 供 AliasMatchEvaluator 判分)
"""
import json


def proc_govreport(src="govreport.jsonl", dst="govreport_flat.jsonl"):
    with open(src, encoding="utf-8") as f, open(dst, "w", encoding="utf-8") as g:
        for line in f:
            item = json.loads(line)
            g.write(json.dumps({
                "report": item["report"],
                "summary": item["summary"],
            }, ensure_ascii=False) + "\n")
    print(f"done -> {dst}")


def proc_multinews(src="multinews.jsonl", dst="multinews_flat.jsonl"):
    with open(src, encoding="utf-8") as f, open(dst, "w", encoding="utf-8") as g:
        for line in f:
            item = json.loads(line)
            text = item["document"].replace("NEWLINE_CHAR", "\n")
            docs = [d.strip() for d in text.split("|||||")]
            doc_text = "\n\n".join(
                f"Document {i + 1}:\n{d}" for i, d in enumerate(docs))
            g.write(json.dumps({
                "document": doc_text,
                "summary": item["summary"].lstrip("– ").strip(),
            }, ensure_ascii=False) + "\n")
    print(f"done -> {dst}")


def proc_triviaqa(src="triviaqa.jsonl", dst="triviaqa_flat.jsonl"):
    with open(src, encoding="utf-8") as f, open(dst, "w", encoding="utf-8") as g:
        for line in f:
            item = json.loads(line)
            ans = item["answer"]
            aliases = list(dict.fromkeys(
                [ans["value"], ans["normalized_value"], *ans.get("aliases", [])]))
            g.write(json.dumps({
                "question": item["question"],
                "aliases": aliases,
            }, ensure_ascii=False) + "\n")
    print(f"done -> {dst}")


if __name__ == "__main__":
    proc_govreport()
    proc_multinews()
    proc_triviaqa()


from mmengine.config import read_base

from ais_bench.benchmark.models import VLLMCustomAPIChat
from ais_bench.benchmark.partitioners import NaivePartitioner
from ais_bench.benchmark.runners.local import LocalRunner
from ais_bench.benchmark.tasks import OpenICLApiInferTask
from ais_bench.benchmark.openicl.icl_prompt_template import PromptTemplate
from ais_bench.benchmark.openicl.icl_retriever import ZeroRetriever
from ais_bench.benchmark.openicl.icl_inferencer import GenInferencer
from ais_bench.benchmark.datasets import CustomDataset
from ais_bench.benchmark.openicl.icl_evaluator import AccEvaluator

with read_base():
    from ais_bench.benchmark.configs.summarizers.example import summarizer

datasets = [
    dict(
        abbr='hitqa',
        type=CustomDataset,
        path='./hitqa_flat.jsonl',          # 预处理后的数据集, 改成实际绝对路径
        reader_cfg=dict(
            input_columns=['question', 'context'],
            output_column='answer',
            # test_range='[0:500]',         # 调试时可先抽样 500 条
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

models = [
    dict(
        attr='service',
        type=VLLMCustomAPIChat,
        abbr='qwen3-8-27b-vllm-chat',
        path='/models/Qwen3.8-27B',      # 权重路径(tokenizer用), 改成实际路径
        model='qwen3-27b',               # 与 vllm serve 的 --served-model-name 一致
        request_rate=0,
        retry=2,
        host_ip='127.0.0.1',
        host_port=8080,
        max_out_len=512,
        batch_size=16,
        generation_kwargs=dict(
            temperature=0,               # 精度评测用贪心, 保证可复现
            top_p=1.0,
            # 若为 thinking 版模型且服务支持, 可关思考:
            # chat_template_kwargs=dict(enable_thinking=False),
        ),
    )
]

infer = dict(
    partitioner=dict(type=NaivePartitioner),
    runner=dict(
        type=LocalRunner,
        max_num_workers=4,
        task=dict(type=OpenICLApiInferTask),
    ),
)

work_dir = 'outputs/hitqa_qwen3_27b/'



import json

SRC = "hitqa.jsonl"          # 原始数据集路径
DST = "hitqa_flat.jsonl"     # 输出路径


def flatten_context(ctx: dict) -> str:
    parts = []
    for title, sents in zip(ctx["title"], ctx["sentences"]):
        parts.append(title + ": " + "".join(sents).strip())
    return "\n".join(parts)


with open(SRC, encoding="utf-8") as f, open(DST, "w", encoding="utf-8") as g:
    for line in f:
        item = json.loads(line)
        g.write(json.dumps({
            "question": item["question"],
            "answer": item["answer"],
            "context": flatten_context(item["context"]),
        }, ensure_ascii=False) + "\n")

print(f"done -> {DST}")
