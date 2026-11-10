VLLM_ASCEND_SPARSE_PREFIX_CACHE_NUM_CHECKPOINTS=64
VLLM_ASCEND_SPARSE_PREFIX_CACHE_ENABLED=1
VLLM_ASCEND_SPARSE_PREFIX_CACHE_STRATEGY=hist_exp_decay
VLLM_ASCEND_SPARSE_PREFIX_CACHE_WARMUP_REQUESTS=13

(Worker_TP2 pid=85316) INFO 11-10 13:03:16 [patch.py:411] Sparse prefix cache enabled (interval=256 tokens).
(Worker_TP0 pid=85314) INFO 11-10 13:03:16 [patch.py:411] Sparse prefix cache enabled (interval=256 tokens).
(Worker_TP3 pid=85317) INFO 11-10 13:03:16 [patch.py:411] Sparse prefix cache enabled (interval=256 tokens).
(Worker_TP1 pid=85315) INFO 11-10 13:03:16 [patch.py:411] Sparse prefix cache enabled (interval=256 tokens).
(Worker_TP0 pid=85314) INFO 11-10 13:03:22 [acl_graph.py:243] Replaying aclgraph
(APIServer pid=85233) INFO 11-10 13:03:30 [loggers.py:271] Engine 000: Avg prompt throughput: 3846.9 tokens/s, Avg generation throughput: 23.1 tokens/s, Running: 1 reqs, Waiting: 0 reqs, GPU KV cache usage: 5.4%, Prefix cache hit rate: 0.0%
(APIServer pid=85233) INFO:     135.82.26.92:33582 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33592 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33600 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33604 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33608 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO 11-10 13:03:40 [loggers.py:271] Engine 000: Avg prompt throughput: 7.0 tokens/s, Avg generation throughput: 28.3 tokens/s, Running: 2 reqs, Waiting: 1 reqs, GPU KV cache usage: 6.2%, Prefix cache hit rate: 26.5%
(APIServer pid=85233) INFO:     135.82.26.92:33616 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33628 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33640 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33642 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33644 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33660 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33664 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33674 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33684 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33696 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33698 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33708 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33722 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33724 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33726 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33740 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33746 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33750 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33754 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33766 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO:     135.82.26.92:33778 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=85233) INFO 11-10 13:03:50 [loggers.py:271] Engine 000: Avg prompt throughput: 3104.8 tokens/s, Avg generation throughput: 2.6 tokens/s, Running: 4 reqs, Waiting: 22 reqs, GPU KV cache usage: 15.6%, Prefix cache hit rate: 4.8%
(APIServer pid=85233) INFO 11-10 13:04:00 [loggers.py:271] Engine 000: Avg prompt throughput: 6955.7 tokens/s, Avg generation throughput: 6.1 tokens/s, Running: 6 reqs, Waiting: 20 reqs, GPU KV cache usage: 25.2%, Prefix cache hit rate: 2.6%
(APIServer pid=85233) INFO 11-10 13:04:10 [loggers.py:271] Engine 000: Avg prompt throughput: 6791.6 tokens/s, Avg generation throughput: 9.2 tokens/s, Running: 7 reqs, Waiting: 19 reqs, GPU KV cache usage: 34.2%, Prefix cache hit rate: 1.8%
(APIServer pid=85233) INFO 11-10 13:04:20 [loggers.py:271] Engine 000: Avg prompt throughput: 7755.1 tokens/s, Avg generation throughput: 12.8 tokens/s, Running: 9 reqs, Waiting: 17 reqs, GPU KV cache usage: 43.9%, Prefix cache hit rate: 1.3%
(APIServer pid=85233) INFO 11-10 13:04:30 [loggers.py:271] Engine 000: Avg prompt throughput: 7328.9 tokens/s, Avg generation throughput: 15.3 tokens/s, Running: 11 reqs, Waiting: 15 reqs, GPU KV cache usage: 52.9%, Prefix cache hit rate: 1.1%
(APIServer pid=85233) INFO 11-10 13:04:40 [loggers.py:271] Engine 000: Avg prompt throughput: 6271.9 tokens/s, Avg generation throughput: 18.6 tokens/s, Running: 13 reqs, Waiting: 13 reqs, GPU KV cache usage: 62.0%, Prefix cache hit rate: 0.9%
(APIServer pid=85233) INFO 11-10 13:04:50 [loggers.py:271] Engine 000: Avg prompt throughput: 6761.9 tokens/s, Avg generation throughput: 21.9 tokens/s, Running: 15 reqs, Waiting: 11 reqs, GPU KV cache usage: 71.2%, Prefix cache hit rate: 0.8%
(APIServer pid=85233) INFO 11-10 13:05:00 [loggers.py:271] Engine 000: Avg prompt throughput: 6705.2 tokens/s, Avg generation throughput: 26.9 tokens/s, Running: 17 reqs, Waiting: 9 reqs, GPU KV cache usage: 80.9%, Prefix cache hit rate: 0.7%
(APIServer pid=85233) INFO 11-10 13:05:10 [loggers.py:271] Engine 000: Avg prompt throughput: 7046.4 tokens/s, Avg generation throughput: 28.5 tokens/s, Running: 19 reqs, Waiting: 7 reqs, GPU KV cache usage: 90.0%, Prefix cache hit rate: 0.6%
(APIServer pid=85233) INFO 11-10 13:05:20 [loggers.py:271] Engine 000: Avg prompt throughput: 3813.2 tokens/s, Avg generation throughput: 31.5 tokens/s, Running: 20 reqs, Waiting: 6 reqs, GPU KV cache usage: 98.8%, Prefix cache hit rate: 0.6%
(APIServer pid=85233) INFO 11-10 13:05:30 [loggers.py:271] Engine 000: Avg prompt throughput: 4093.8 tokens/s, Avg generation throughput: 321.9 tokens/s, Running: 20 reqs, Waiting: 6 reqs, GPU KV cache usage: 99.1%, Prefix cache hit rate: 0.3%
(APIServer pid=85233) INFO 11-10 13:05:40 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 335.7 tokens/s, Running: 20 reqs, Waiting: 6 reqs, GPU KV cache usage: 99.6%, Prefix cache hit rate: 0.2%
(APIServer pid=85233) INFO 11-10 13:05:50 [loggers.py:271] Engine 000: Avg prompt throughput: 463.4 tokens/s, Avg generation throughput: 49.9 tokens/s, Running: 20 reqs, Waiting: 4 reqs, GPU KV cache usage: 99.2%, Prefix cache hit rate: 0.2%
(APIServer pid=85233) INFO 11-10 13:06:00 [loggers.py:271] Engine 000: Avg prompt throughput: 3871.3 tokens/s, Avg generation throughput: 44.7 tokens/s, Running: 19 reqs, Waiting: 2 reqs, GPU KV cache usage: 92.9%, Prefix cache hit rate: 0.2%
(APIServer pid=85233) INFO 11-10 13:06:10 [loggers.py:271] Engine 000: Avg prompt throughput: 4186.0 tokens/s, Avg generation throughput: 30.0 tokens/s, Running: 19 reqs, Waiting: 0 reqs, GPU KV cache usage: 91.4%, Prefix cache hit rate: 0.2%
(APIServer pid=85233) INFO 11-10 13:06:20 [loggers.py:271] Engine 000: Avg prompt throughput: 6951.1 tokens/s, Avg generation throughput: 138.9 tokens/s, Running: 8 reqs, Waiting: 0 reqs, GPU KV cache usage: 41.8%, Prefix cache hit rate: 0.2%
(APIServer pid=85233) INFO 11-10 13:06:30 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 155.0 tokens/s, Running: 6 reqs, Waiting: 0 reqs, GPU KV cache usage: 30.8%, Prefix cache hit rate: 0.2%
(APIServer pid=85233) INFO 11-10 13:06:40 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 81.4 tokens/s, Running: 0 reqs, Waiting: 0 reqs, GPU KV cache usage: 0.0%, Prefix cache hit rate: 0.2%
(APIServer pid=85233) INFO 11-10 13:06:50 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 0.0 tokens/s, Running: 0 reqs, Waiting: 0 reqs, GPU KV cache usage: 0.0%, Prefix cache hit rate: 0.2%
