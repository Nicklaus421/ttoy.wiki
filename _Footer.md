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
