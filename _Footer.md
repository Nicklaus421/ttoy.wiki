import re
  import string

  from .icl_base_evaluator import BaseEvaluator   # 文件名若不是 icl_base_evaluator.py, ls 该目录确认                   
   
                                                                                                                        
  class RougeEvaluator(BaseEvaluator):                                                                                
      """摘要任务 ROUGE 评测 (rouge1/rouge2/rougeL F1)."""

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
                                                                                                                        
  2. 注册到包导出
                                                                                                                        
  在同目录 __init__.py 末尾追加一行：                                                                                 

  from .custom_evaluator import RougeEvaluator, AliasMatchEvaluator
                                                                                                                        
  3. 修改配置文件
                                                                                                                        
  把 custom_summ_qa.py 里的两处改动：                                                                                 

  - 删除两个 class ...Evaluator(...) 定义（约第 21–55 行）；                                                            
  - 导入行改为：
                                                                                                                        
  from ais_bench.benchmark.openicl.icl_evaluator import (                                                             
      BaseEvaluator, AccEvaluator, RougeEvaluator, AliasMatchEvaluator)

  （BaseEvaluator 不再用到的话可以去掉。）其余部分不变。

  4. 重新执行

  ais_bench ais_bench/configs/api_examples/custom_summ_qa.py --debug