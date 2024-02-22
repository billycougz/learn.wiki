* https://www.youtube.com/watch?v=zduSFxRajkE
* https://github.com/karpathy/minbpe
* https://colab.research.google.com/drive/1y0KnCFZvGVf_odSfcNAws6kcDD7HsI0L?usp=sharing
* https://tiktokenizer.vercel.app/

* 40:30 Tokenizer is a translation layer between raw text and token sequence (can both encode and decode)
* LLM is trained after tokenizer is trained (separate stage and training sets)
* The more text the tokenizer is trained on, the more token merges that can occur, the shorter the token sequences will be (which is beneficial due to the finite context space)

Character level vs chunk level

Byte Level Encoding - 

The character chunks that are broken into tokens is arbitrary
English will uses fewer tokens for the same sentence in another language due to tokenization design/training
Indentation (Python) has an impact
Later GPT models use fewer tokens 

Unicode code point
Encodings - e.g., UTF-8 - translates the code point to byte string
UTF-8 is backwards compatible with ASCII

Byte Pairing Algorithm 

Vocabulary size = 256 raw byte tokens + # of merges + # special tokens (endoftext)
Empirical hyperparameter, ~100,000 size in GPT

35:00
* Raw text
* Encode to bytes using utf-8 encoding 
* Convert bytes to list of int to make it easier to work with

Compress:
Merge/replace occurrences to mint new tokens

Sequence of tokens can fail decoding if invalid utf-8 (128)

59:00 - Tokenizers in LLMs (GPT-2 paper and source code)
We don't have the training code for GPT-2 tokenizer but we do have the inferencing code use for encode/decode
Enforce merging rules though regex (don't merge sequences of certain characters, e.g., punctuation)
Each chunk broken matches by the regex is considered independently for merging
Prepend spaces 
Special tokens - fill in middle (FIM)

Tiktoken is OpenAI's tokenizer
Google Sentencepiece is another tokenizer (used by Llama, Mistral)

Sentencepiece has a lot of config, can do both training and inference, baggage over time

Normalizing text used to be prevalent in NPL before LLMs (machine translation, text classification e.g., remove whitespace, turn to lowercase), but with LLMs we don't want to modify the raw data

