Traceback (most recent call last):
  File "/workspace/benchmark-3.1-20260119-master/ais_bench/benchmark/cli/config_manager.py", line 339, in _dump_and_reload_config
    self.cfg = Config.fromfile(output_config_path, format_python_code=False)
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/local/python3.12.13/lib/python3.12/site-packages/mmengine/config/config.py", line 460, in fromfile
    lazy_import is None and not Config._is_lazy_import(filename):
                                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/local/python3.12.13/lib/python3.12/site-packages/mmengine/config/config.py", line 1664, in _is_lazy_import
    parsed_codes = ast.parse(codes_str)
                   ^^^^^^^^^^^^^^^^^^^^
  File "/usr/local/python3.12.13/lib/python3.12/ast.py", line 52, in parse
    return compile(source, filename, mode, flags,
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<unknown>", line 206
    re=<module 're' from '/usr/local/python3.12.13/lib/python3.12/re/__init__.py'>
       ^
SyntaxError: invalid syntax

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/usr/local/python3.12.13/bin/ais_bench", line 6, in <module>
    sys.exit(main())
             ^^^^^^
  File "/workspace/benchmark-3.1-20260119-master/ais_bench/benchmark/cli/main.py", line 6, in main
    task_manager.run()
  File "/workspace/benchmark-3.1-20260119-master/ais_bench/benchmark/cli/task_manager.py", line 35, in run
    cfg = self.config_manager.load_config(self.workflow)
          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/workspace/benchmark-3.1-20260119-master/ais_bench/benchmark/cli/config_manager.py", line 105, in load_config
    self._dump_and_reload_config()
  File "/workspace/benchmark-3.1-20260119-master/ais_bench/benchmark/cli/config_manager.py", line 341, in _dump_and_reload_config
    raise AISBenchConfigError(TMAN_CODES.INVAILD_SYNTAX_IN_CFG_CONTENT, f'Config file {output_config_path} contain invaild syntax: {e}')
ais_bench.benchmark.utils.logging.exceptions.AISBenchConfigError: [TMAN-CFG-001]invaild syntax in config content. Config file outputs/summ_qa_qwen3_27b/20260911_022807/configs/20260911_022807_15806.py contain invaild syntax: invalid syntax (<unknown>, line 206) | Visit https://ais-bench-benchmark-rf.readthedocs.io/zh-cn/latest/faqs/error_codes.html#tman-cfg-001 for further help.
[ERROR] 2026-09-11-02:28:22 (PID:15806, Device:-1, RankID:-1) ERR99999 UNKNOWN applicaiton exception