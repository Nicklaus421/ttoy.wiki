vllm serve /home-host/models/Qwen3.6-35B-A3B-w8a8/ --quantization ascend --tensor-parallel-size 1 \
--dtype float16 --host 0.0.0.0 --port 8090 --served-model-name Qwen3-5 --language-model-only \
--gpu_memory_utilization 0.96 --max_num_seqs 18  --max-model-len 3096 \
--additional-config '{"hybrimoe_config": {"enabled": true, "npu_cache_slots_per_layer": 192, "enable_cpu_experts": false, "prefetch_interval": 1, "prefetch_size": 4, "profile_phases": true}}'

#!/bin/bash

# 时延测试脚本
# ========== 配置参数 ==========
TOTAL_REQUESTS=5          # 总请求次数
WARMUP_REQUESTS=1          # 预热次数（不计入统计）
CONCURRENT=1               # 并发数（设为1为串行，>1为并发）
MODEL="Qwen3-5"
PROMPT="请用50个字写一篇小作文，仅限50字"
MAX_TOKENS=50
URL="http://localhost:8090/v1/completions"

# ========== 颜色输出 ==========
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # No Color

# ========== 测试函数 ==========
test_single() {
    local start=$(date +%s%N)
    curl -s -X POST "$URL" \
        -H "Content-Type: application/json" \
        -d "{
            \"model\": \"$MODEL\",
            \"prompt\": \"$PROMPT\",
            \"max_tokens\": $MAX_TOKENS,
            \"temperature\": 0
        }"
    echo ""
    local end=$(date +%s%N)
    echo $(( ($end - $start) / 1000000 ))  # 返回毫秒
}

# ========== 主流程 ==========
echo "=========================================="
echo "  模型推理时延测试"
echo "  模型: $MODEL"
echo "  总请求: $TOTAL_REQUESTS (预热: $WARMUP_REQUESTS)"
echo "  并发: $CONCURRENT"
echo "=========================================="

# 预热
echo -e "${YELLOW}预热中...${NC}"
for ((i=1; i<=$WARMUP_REQUESTS; i++)); do
    test_single > /dev/null
    echo -n "."
done
echo -e " ${GREEN}完成${NC}"

# 正式测试
echo -e "\n${YELLOW}开始测试...${NC}"
latencies=()
total=0
min=999999
max=0

for ((i=1; i<=$TOTAL_REQUESTS; i++)); do
    # 进度显示
    printf "\r进度: [%-${TOTAL_REQUESTS}s] %d/%d" \
        "$(printf '#%.0s' $(seq 1 $i))" $i $TOTAL_REQUESTS
    
    lat=$(test_single)
    latencies+=($lat)
    total=$((total + lat))
    
    # 更新最小/最大值
    [ $lat -lt $min ] && min=$lat
    [ $lat -gt $max ] && max=$lat
done

# ========== 统计结果 ==========
avg=$((total / TOTAL_REQUESTS))

# 计算P50/P90/P99
sorted=($(printf '%s\n' "${latencies[@]}" | sort -n))
p50=${sorted[$((TOTAL_REQUESTS * 50 / 100))]}
p90=${sorted[$((TOTAL_REQUESTS * 90 / 100))]}
p99=${sorted[$((TOTAL_REQUESTS * 99 / 100))]}

echo -e "\n\n=========================================="
echo -e "${GREEN}测试结果${NC}"
echo "=========================================="
echo -e "总请求数: $TOTAL_REQUESTS"
echo -e "平均时延: ${GREEN}${avg} ms${NC}"
echo -e "最小时延: ${min} ms"
echo -e "最大时延: ${max} ms"
echo -e "P50: ${p50} ms"
echo -e "P90: ${p90} ms"
echo -e "P99: ${p99} ms"
echo "=========================================="