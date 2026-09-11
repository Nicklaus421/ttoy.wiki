"""Historical field conversion; new CLI writes to a new directory only."""
import argparse
import json
from pathlib import Path

def convert_hotpotqa():
    items = [json.loads(l) for l in open(f"{SRC}/hotpotqa.jsonl")]
    out = []
    for item in items:
        ctx = item["context"]
        parts = []
        for i, title in enumerate(ctx["title"]):
            sents = ctx["sentences"][i] if i < len(ctx["sentences"]) else []
            text = " ".join(sents)
            parts.append(f"{title}: {text}")
        context = "\n".join(parts)
        out.append({
            "input": item["question"],
            "context": context,
            "answers": [item["answer"]],
            "length": len(context) // 4,
            "dataset": "hotpotqa",
            "language": "en",
            "all_classes": [],
            "_id": item.get("id", ""),
        })
    return out

def convert_triviaqa():
    items = [json.loads(l) for l in open(f"{SRC}/triviaqa.jsonl")]
    out = []
    for item in items:
        ctx = item["entity_pages"]["wiki_context"]
        context = "\n".join(ctx)
        max_chars = 120000
        if len(context) > max_chars:
            context = context[:max_chars]
        ans = item["answer"]
        answers = [ans["value"]] + [a for a in ans.get("aliases", []) if a != ans["value"]][:10]
        out.append({
            "input": item["question"],
            "context": context,
            "answers": answers,
            "length": len(context) // 4,
            "dataset": "triviaqa",
            "language": "en",
            "all_classes": [],
            "_id": item.get("question_id", ""),
        })
    return out

def convert_multinews():
    items = [json.loads(l) for l in open(f"{SRC}/multinews.jsonl")]
    out = []
    for item in items:
        context = item["document"].replace("NEWLINE_CHAR", "\n")
        max_chars = 30000
        if len(context) > max_chars:
            context = context[:max_chars]
        out.append({
            "input": "",
            "context": context,
            "answers": [item["summary"]],
            "length": len(context) // 4,
            "dataset": "multi_news",
            "language": "en",
            "all_classes": [],
            "_id": "",
        })
    return out

def convert_govreport():
    items = [json.loads(l) for l in open(f"{SRC}/govreport.jsonl")]
    out = []
    for item in items:
        context = item["report"]
        max_chars = 35000
        if len(context) > max_chars:
            context = context[:max_chars]
        out.append({
            "input": "",
            "context": context,
            "answers": [item["summary"]],
            "length": len(context) // 4,
            "dataset": "gov_report",
            "language": "en",
            "all_classes": [],
            "_id": "",
        })
    return out

def main():
    global SRC
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument('--source', type=Path, required=True)
    parser.add_argument('--output', type=Path, required=True)
    args = parser.parse_args()
    SRC = str(args.source.resolve())
    if args.output.exists():
        raise ValueError('Use a new output directory; existing data is never replaced')
    converters = {'hotpotqa': convert_hotpotqa, 'triviaqa': convert_triviaqa,
                  'multi_news': convert_multinews, 'gov_report': convert_govreport}
    results = {name: fn() for name, fn in converters.items()}
    assert all(len(rows) == 500 for rows in results.values()), 'Expected 500 rows per task'
    args.output.mkdir(parents=True)
    for name, rows in results.items():
        with (args.output / (name + '.jsonl')).open('x') as stream:
            stream.write(''.join(json.dumps(row, ensure_ascii=False) + '\n' for row in rows))
        print(name, len(rows))

if __name__ == '__main__':
    main()



from mmengine.config import read_base

from ais_bench.benchmark.models import VLLMCustomAPIChat
from ais_bench.benchmark.partitioners import NaivePartitioner
from ais_bench.benchmark.runners.local import LocalRunner
from ais_bench.benchmark.tasks import OpenICLApiInferTask
from ais_bench.benchmark.openicl.icl_prompt_template import PromptTemplate
from ais_bench.benchmark.openicl.icl_retriever import ZeroRetriever
from ais_bench.benchmark.openicl.icl_inferencer import GenInferencer
from ais_bench.benchmark.datasets import CustomDataset
from ais_bench.benchmark.openicl.icl_evaluator import (AccEvaluator, RougeEvaluator, AliasMatchEvaluator)
from ais_bench.benchmark.datasets import LongBenchF1Evaluator, LongBenchRougeEvaluator
from ais_bench.benchmark.datasets import LongBenchgov_reportDataset, LongBenchhotpotqaDataset, LongBenchtriviaqaDataset, LongBenchmulti_newsDataset, triviaqa_postprocess


with read_base():
    from ais_bench.benchmark.configs.summarizers.example import summarizer
    from ais_bench.benchmark.configs.models.vllm_api.vllm_api_general_chat import models as vllm_api_general_chat


_gen_infer = dict(retriever=dict(type=ZeroRetriever), inferencer=dict(type=GenInferencer))

datasets = [
    dict(
        abbr='hotpotqa',
        type=LongBenchhotpotqaDataset,
        path='/workspace/datasets/convertered/hotpotqa.jsonl',
        reader_cfg=dict(
            input_columns=['context', 'input'],
            output_column='answer',
            train_split='test',
            test_split='test',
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
                                'The following are given passages:\n{context}\n\nAnswer the question based on the given passages.'
                                'Only give me the answer and do not output any other words.\n\nQuestion: {input}\nAnswer:'
                            ),
                        ),
                    ],
                ),
            ),
            retriever=dict(type=ZeroRetriever),
            inferencer=dict(type=GenInferencer),
        ),
        eval_cfg=dict(
            evaluator=dict(type=LongBenchF1Evaluator),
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
