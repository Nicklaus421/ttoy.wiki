VLLM_ASCEND_SPARSE_PREFIX_CACHE_NUM_CHECKPOINTS=64
VLLM_ASCEND_SPARSE_PREFIX_CACHE_ENABLED=1
VLLM_ASCEND_SPARSE_PREFIX_CACHE_STRATEGY=fixed_interval
VLLM_ASCEND_SPARSE_PREFIX_CACHE_WARMUP_REQUESTS=32

(Worker_TP1 pid=88734) INFO 11-10 13:54:56 [patch.py:411] Sparse prefix cache enabled (interval=256 tokens).
(Worker_TP0 pid=88733) INFO 11-10 13:54:56 [patch.py:411] Sparse prefix cache enabled (interval=256 tokens).
(Worker_TP3 pid=88736) INFO 11-10 13:54:56 [patch.py:411] Sparse prefix cache enabled (interval=256 tokens).
(APIServer pid=88673) INFO 11-10 13:55:05 [loggers.py:271] Engine 000: Avg prompt throughput: 3283.7 tokens/s, Avg generation throughput: 0.6 tokens/s, Running: 2 reqs, Waiting: 30 reqs, GPU KV cache usage: 8.9%, Prefix cache hit rate: 0.0%
(APIServer pid=88673) INFO 11-10 13:55:15 [loggers.py:271] Engine 000: Avg prompt throughput: 6509.9 tokens/s, Avg generation throughput: 4.1 tokens/s, Running: 4 reqs, Waiting: 28 reqs, GPU KV cache usage: 18.5%, Prefix cache hit rate: 0.0%
(APIServer pid=88673) INFO 11-10 13:55:25 [loggers.py:271] Engine 000: Avg prompt throughput: 6555.0 tokens/s, Avg generation throughput: 7.4 tokens/s, Running: 6 reqs, Waiting: 26 reqs, GPU KV cache usage: 27.6%, Prefix cache hit rate: 0.0%
(APIServer pid=88673) INFO 11-10 13:55:35 [loggers.py:271] Engine 000: Avg prompt throughput: 6566.7 tokens/s, Avg generation throughput: 11.4 tokens/s, Running: 9 reqs, Waiting: 23 reqs, GPU KV cache usage: 37.5%, Prefix cache hit rate: 0.0%
(APIServer pid=88673) INFO 11-10 13:55:45 [loggers.py:271] Engine 000: Avg prompt throughput: 6520.2 tokens/s, Avg generation throughput: 15.2 tokens/s, Running: 11 reqs, Waiting: 21 reqs, GPU KV cache usage: 47.4%, Prefix cache hit rate: 0.0%
(APIServer pid=88673) INFO 11-10 13:55:55 [loggers.py:271] Engine 000: Avg prompt throughput: 6588.5 tokens/s, Avg generation throughput: 18.6 tokens/s, Running: 15 reqs, Waiting: 17 reqs, GPU KV cache usage: 57.3%, Prefix cache hit rate: 7.6%
(APIServer pid=88673) INFO 11-10 13:56:05 [loggers.py:271] Engine 000: Avg prompt throughput: 6682.0 tokens/s, Avg generation throughput: 25.4 tokens/s, Running: 20 reqs, Waiting: 12 reqs, GPU KV cache usage: 67.1%, Prefix cache hit rate: 14.4%
(APIServer pid=88673) INFO 11-10 13:56:15 [loggers.py:271] Engine 000: Avg prompt throughput: 6669.7 tokens/s, Avg generation throughput: 33.5 tokens/s, Running: 23 reqs, Waiting: 9 reqs, GPU KV cache usage: 76.8%, Prefix cache hit rate: 13.3%
(APIServer pid=88673) INFO 11-10 13:56:25 [loggers.py:271] Engine 000: Avg prompt throughput: 6506.1 tokens/s, Avg generation throughput: 38.1 tokens/s, Running: 25 reqs, Waiting: 7 reqs, GPU KV cache usage: 85.9%, Prefix cache hit rate: 11.8%
(APIServer pid=88673) INFO 11-10 13:56:35 [loggers.py:271] Engine 000: Avg prompt throughput: 6495.0 tokens/s, Avg generation throughput: 41.4 tokens/s, Running: 28 reqs, Waiting: 4 reqs, GPU KV cache usage: 95.5%, Prefix cache hit rate: 11.2%
(Worker_TP0 pid=88733) INFO 11-10 13:56:40 [acl_graph.py:243] Replaying aclgraph
(APIServer pid=88673) INFO 11-10 13:56:45 [loggers.py:271] Engine 000: Avg prompt throughput: 6526.1 tokens/s, Avg generation throughput: 202.7 tokens/s, Running: 28 reqs, Waiting: 4 reqs, GPU KV cache usage: 99.7%, Prefix cache hit rate: 8.3%
(APIServer pid=88673) INFO 11-10 13:56:55 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 405.0 tokens/s, Running: 26 reqs, Waiting: 6 reqs, GPU KV cache usage: 95.2%, Prefix cache hit rate: 7.5%
(APIServer pid=88673) INFO:     135.82.26.92:40556 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=88673) INFO 11-10 13:57:05 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 340.2 tokens/s, Running: 27 reqs, Waiting: 5 reqs, GPU KV cache usage: 96.0%, Prefix cache hit rate: 7.4%
(APIServer pid=88673) INFO:     135.82.26.92:40558 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=88673) INFO:     135.82.26.92:40570 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=88673) INFO 11-10 13:57:15 [loggers.py:271] Engine 000: Avg prompt throughput: 3455.4 tokens/s, Avg generation throughput: 51.6 tokens/s, Running: 31 reqs, Waiting: 1 reqs, GPU KV cache usage: 97.1%, Prefix cache hit rate: 8.3%
(APIServer pid=88673) INFO:     135.82.26.92:40576 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=88673) INFO:     135.82.26.92:40590 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=88673) INFO:     135.82.26.92:40592 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=88673) INFO:     135.82.26.92:40600 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=88673) INFO:     135.82.26.92:40606 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=88673) INFO:     135.82.26.92:40622 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=88673) INFO 11-10 13:57:25 [loggers.py:271] Engine 000: Avg prompt throughput: 3338.4 tokens/s, Avg generation throughput: 142.2 tokens/s, Running: 26 reqs, Waiting: 6 reqs, GPU KV cache usage: 99.6%, Prefix cache hit rate: 7.5%
(APIServer pid=88673) INFO:     135.82.26.92:40632 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=88673) INFO:     135.82.26.92:40656 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=88673) INFO:     135.82.26.92:40640 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=88673) INFO:     135.82.26.92:40648 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=88673) INFO:     135.82.26.92:40662 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=88673) INFO 11-10 13:57:35 [loggers.py:271] Engine 000: Avg prompt throughput: 632.6 tokens/s, Avg generation throughput: 57.3 tokens/s, Running: 26 reqs, Waiting: 6 reqs, GPU KV cache usage: 99.3%, Prefix cache hit rate: 7.7%

(APIServer pid=88673) INFO 11-10 14:06:45 [loggers.py:271] Engine 000: Avg prompt throughput: 134.2 tokens/s, Avg generation throughput: 195.7 tokens/s, Running: 21 reqs, Waiting: 11 reqs, GPU KV cache usage: 97.7%, Prefix cache hit rate: 8.7%
(APIServer pid=88673) INFO:     135.82.26.92:40790 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=88673) INFO:     135.82.26.92:40824 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=88673) INFO:     135.82.26.92:40558 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=88673) INFO 11-10 14:06:55 [loggers.py:271] Engine 000: Avg prompt throughput: 6739.5 tokens/s, Avg generation throughput: 35.9 tokens/s, Running: 20 reqs, Waiting: 11 reqs, GPU KV cache usage: 92.7%, Prefix cache hit rate: 9.1%
(APIServer pid=88673) INFO:     135.82.26.92:40576 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=88673) INFO 11-10 14:07:05 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 33.6 tokens/s, Running: 21 reqs, Waiting: 11 reqs, GPU KV cache usage: 96.9%, Prefix cache hit rate: 9.3%
(APIServer pid=88673) INFO:     135.82.26.92:40570 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=88673) INFO 11-10 14:07:15 [loggers.py:271] Engine 000: Avg prompt throughput: 6821.4 tokens/s, Avg generation throughput: 103.6 tokens/s, Running: 24 reqs, Waiting: 8 reqs, GPU KV cache usage: 99.4%, Prefix cache hit rate: 13.7%
(APIServer pid=88673) INFO:     135.82.26.92:40592 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=88673) INFO 11-10 14:07:25 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 311.8 tokens/s, Running: 23 reqs, Waiting: 9 reqs, GPU KV cache usage: 99.6%, Prefix cache hit rate: 21.8%

(APIServer pid=88673) INFO 11-10 14:10:05 [loggers.py:271] Engine 000: Avg prompt throughput: 298.0 tokens/s, Avg generation throughput: 156.1 tokens/s, Running: 23 reqs, Waiting: 8 reqs, GPU KV cache usage: 95.5%, Prefix cache hit rate: 50.3%
(APIServer pid=88673) INFO:     135.82.26.92:40770 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(APIServer pid=88673) INFO 11-10 14:10:15 [loggers.py:271] Engine 000: Avg prompt throughput: 3595.1 tokens/s, Avg generation throughput: 186.7 tokens/s, Running: 30 reqs, Waiting: 2 reqs, GPU KV cache usage: 98.4%, Prefix cache hit rate: 51.5%
(APIServer pid=88673) INFO 11-10 14:10:25 [loggers.py:271] Engine 000: Avg prompt throughput: 3283.2 tokens/s, Avg generation throughput: 154.1 tokens/s, Running: 29 reqs, Waiting: 0 reqs, GPU KV cache usage: 95.5%, Prefix cache hit rate: 48.8%
(APIServer pid=88673) INFO 11-10 14:10:35 [loggers.py:271] Engine 000: Avg prompt throughput: 3233.6 tokens/s, Avg generation throughput: 266.8 tokens/s, Running: 19 reqs, Waiting: 0 reqs, GPU KV cache usage: 71.8%, Prefix cache hit rate: 48.8%
(APIServer pid=88673) INFO 11-10 14:10:45 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 336.1 tokens/s, Running: 15 reqs, Waiting: 0 reqs, GPU KV cache usage: 70.6%, Prefix cache hit rate: 48.8%
(APIServer pid=88673) INFO 11-10 14:10:55 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 164.9 tokens/s, Running: 0 reqs, Waiting: 0 reqs, GPU KV cache usage: 0.0%, Prefix cache hit rate: 48.8%
(APIServer pid=88673) INFO 11-10 14:11:05 [loggers.py:271] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 0.0 tokens/s, Running: 0 reqs, Waiting: 0 reqs, GPU KV cache usage: 0.0%, Prefix cache hit rate: 48.8%