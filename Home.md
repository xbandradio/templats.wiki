Welcome to the templats wiki!
===== Application Startup at 2024-04-25 00:50:35 =====

2024-04-25 02:52:38.509508: I tensorflow/core/util/port.cc:113] oneDNN custom operations are on. You may see slightly different numerical results due to floating-point round-off errors from different computation orders. To turn them off, set the environment variable `TF_ENABLE_ONEDNN_OPTS=0`.
2024-04-25 02:52:38.556780: E external/local_xla/xla/stream_executor/cuda/cuda_dnn.cc:9261] Unable to register cuDNN factory: Attempting to register factory for plugin cuDNN when one has already been registered
2024-04-25 02:52:38.556810: E external/local_xla/xla/stream_executor/cuda/cuda_fft.cc:607] Unable to register cuFFT factory: Attempting to register factory for plugin cuFFT when one has already been registered
2024-04-25 02:52:38.558119: E external/local_xla/xla/stream_executor/cuda/cuda_blas.cc:1515] Unable to register cuBLAS factory: Attempting to register factory for plugin cuBLAS when one has already been registered
2024-04-25 02:52:38.565211: I tensorflow/core/platform/cpu_feature_guard.cc:182] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 AVX512F AVX512_VNNI FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
2024-04-25 02:52:39.582136: W tensorflow/compiler/tf2tensorrt/utils/py_utils.cc:38] TF-TRT Warning: Could not find TensorRT
[nltk_data] Downloading package stopwords to /home/user/nltk_data...
[nltk_data]   Unzipping corpora/stopwords.zip.
[nltk_data] Downloading package punkt to /home/user/nltk_data...
[nltk_data]   Unzipping tokenizers/punkt.zip.


tokenizer_config.json:   0%|          | 0.00/881 [00:00<?, ?B/s]
tokenizer_config.json: 100%|██████████| 881/881 [00:00<00:00, 4.22MB/s]


tokenizer.model:   0%|          | 0.00/500k [00:00<?, ?B/s]
tokenizer.model: 100%|██████████| 500k/500k [00:00<00:00, 135MB/s]


special_tokens_map.json:   0%|          | 0.00/399 [00:00<?, ?B/s]
special_tokens_map.json: 100%|██████████| 399/399 [00:00<00:00, 2.37MB/s]
You are using the default legacy behaviour of the <class 'transformers.models.llama.tokenization_llama.LlamaTokenizer'>. This is expected, and simply means that the `legacy` (previous) behavior will be used so nothing changes for you. If you want to use the new behaviour, set `legacy=False`. This should only be set if you understand what it means, and thoroughly read the reason why this was added as explained in https://github.com/huggingface/transformers/pull/24565


config.json:   0%|          | 0.00/550 [00:00<?, ?B/s]
config.json: 100%|██████████| 550/550 [00:00<00:00, 3.23MB/s]


pytorch_model.bin.index.json:   0%|          | 0.00/26.8k [00:00<?, ?B/s]
pytorch_model.bin.index.json: 100%|██████████| 26.8k/26.8k [00:00<00:00, 117MB/s]


Downloading shards:   0%|          | 0/14 [00:00<?, ?it/s]

pytorch_model-00001-of-00014.bin:   0%|          | 0.00/1.96G [00:00<?, ?B/s]

pytorch_model-00001-of-00014.bin:   1%|          | 21.0M/1.96G [00:02<03:45, 8.62MB/s]

pytorch_model-00001-of-00014.bin:  54%|█████▍    | 1.06G/1.96G [00:03<00:02, 325MB/s] 
pytorch_model-00001-of-00014.bin: 100%|█████████▉| 1.96G/1.96G [00:04<00:00, 414MB/s]


Downloading shards:   7%|▋         | 1/14 [00:04<01:04,  4.98s/it]

pytorch_model-00002-of-00014.bin:   0%|          | 0.00/1.93G [00:00<?, ?B/s]

pytorch_model-00002-of-00014.bin:   2%|▏         | 31.5M/1.93G [00:01<01:42, 18.5MB/s]

pytorch_model-00002-of-00014.bin:   3%|▎         | 62.9M/1.93G [00:02<01:17, 24.1MB/s]

pytorch_model-00002-of-00014.bin:  52%|█████▏    | 1.01G/1.93G [00:03<00:02, 383MB/s] 

pytorch_model-00002-of-00014.bin:  75%|███████▌  | 1.45G/1.93G [00:07<00:02, 204MB/s]
pytorch_model-00002-of-00014.bin: 100%|█████████▉| 1.93G/1.93G [00:08<00:00, 241MB/s]


Downloading shards:  14%|█▍        | 2/14 [00:13<01:23,  6.97s/it]

pytorch_model-00003-of-00014.bin:   0%|          | 0.00/1.93G [00:00<?, ?B/s]

pytorch_model-00003-of-00014.bin:   2%|▏         | 31.5M/1.93G [00:03<03:25, 9.27MB/s]

pytorch_model-00003-of-00014.bin:   4%|▍         | 73.4M/1.93G [00:05<01:59, 15.6MB/s]

pytorch_model-00003-of-00014.bin:  17%|█▋        | 336M/1.93G [00:06<00:21, 75.2MB/s] 

pytorch_model-00003-of-00014.bin:  53%|█████▎    | 1.02G/1.93G [00:07<00:03, 231MB/s]

pytorch_model-00003-of-00014.bin:  70%|███████   | 1.36G/1.93G [00:11<00:04, 141MB/s]
pytorch_model-00003-of-00014.bin: 100%|█████████▉| 1.93G/1.93G [00:12<00:00, 159MB/s]


Downloading shards:  21%|██▏       | 3/14 [00:25<01:44,  9.47s/it]

pytorch_model-00004-of-00014.bin:   0%|          | 0.00/1.98G [00:00<?, ?B/s]

pytorch_model-00004-of-00014.bin:   2%|▏         | 31.5M/1.98G [00:01<02:00, 16.2MB/s]

pytorch_model-00004-of-00014.bin:   3%|▎         | 62.9M/1.98G [00:03<01:26, 22.1MB/s]

pytorch_model-00004-of-00014.bin:   6%|▌         | 115M/1.98G [00:04<01:01, 30.2MB/s] 

pytorch_model-00004-of-00014.bin:  15%|█▍        | 294M/1.98G [00:05<00:21, 78.2MB/s]

pytorch_model-00004-of-00014.bin:  24%|██▍       | 482M/1.98G [00:06<00:13, 112MB/s] 

pytorch_model-00004-of-00014.bin:  48%|████▊     | 944M/1.98G [00:07<00:04, 219MB/s]

pytorch_model-00004-of-00014.bin:  60%|█████▉    | 1.18G/1.98G [00:10<00:05, 137MB/s]

pytorch_model-00004-of-00014.bin:  69%|██████▉   | 1.37G/1.98G [00:11<00:04, 147MB/s]
pytorch_model-00004-of-00014.bin: 100%|█████████▉| 1.98G/1.98G [00:12<00:00, 160MB/s]


Downloading shards:  29%|██▊       | 4/14 [00:38<01:47, 10.75s/it]

pytorch_model-00005-of-00014.bin:   0%|          | 0.00/1.89G [00:00<?, ?B/s]

pytorch_model-00005-of-00014.bin:   1%|          | 10.5M/1.89G [00:02<06:45, 4.62MB/s]

pytorch_model-00005-of-00014.bin:   2%|▏         | 41.9M/1.89G [00:03<02:24, 12.7MB/s]

pytorch_model-00005-of-00014.bin:   9%|▉         | 178M/1.89G [00:04<00:32, 52.1MB/s] 

pytorch_model-00005-of-00014.bin:  26%|██▌       | 493M/1.89G [00:05<00:10, 133MB/s] 

pytorch_model-00005-of-00014.bin:  52%|█████▏    | 975M/1.89G [00:06<00:03, 230MB/s]

pytorch_model-00005-of-00014.bin:  66%|██████▌   | 1.24G/1.89G [00:10<00:05, 127MB/s]
pytorch_model-00005-of-00014.bin: 100%|█████████▉| 1.89G/1.89G [00:11<00:00, 163MB/s]


Downloading shards:  36%|███▌      | 5/14 [00:50<01:40, 11.16s/it]

pytorch_model-00006-of-00014.bin:   0%|          | 0.00/1.98G [00:00<?, ?B/s]

pytorch_model-00006-of-00014.bin:   1%|          | 10.5M/1.98G [00:05<18:07, 1.81MB/s]

pytorch_model-00006-of-00014.bin:  53%|█████▎    | 1.06G/1.98G [00:10<00:07, 116MB/s] 

pytorch_model-00006-of-00014.bin:  69%|██████▉   | 1.37G/1.98G [00:11<00:04, 142MB/s]
pytorch_model-00006-of-00014.bin: 100%|█████████▉| 1.98G/1.98G [00:12<00:00, 162MB/s]


Downloading shards:  43%|████▎     | 6/14 [01:02<01:33, 11.64s/it]

pytorch_model-00007-of-00014.bin:   0%|          | 0.00/1.93G [00:00<?, ?B/s]

pytorch_model-00007-of-00014.bin:   1%|          | 10.5M/1.93G [00:01<05:11, 6.18MB/s]

pytorch_model-00007-of-00014.bin:   1%|          | 21.0M/1.93G [00:03<04:51, 6.55MB/s]

pytorch_model-00007-of-00014.bin:   2%|▏         | 41.9M/1.93G [00:04<03:02, 10.3MB/s]

pytorch_model-00007-of-00014.bin:  12%|█▏        | 231M/1.93G [00:05<00:26, 63.9MB/s] 

pytorch_model-00007-of-00014.bin:  46%|████▌     | 891M/1.93G [00:06<00:04, 241MB/s] 

pytorch_model-00007-of-00014.bin:  61%|██████    | 1.18G/1.93G [00:10<00:05, 132MB/s]
pytorch_model-00007-of-00014.bin: 100%|█████████▉| 1.93G/1.93G [00:11<00:00, 164MB/s]


Downloading shards:  50%|█████     | 7/14 [01:15<01:22, 11.80s/it]

pytorch_model-00008-of-00014.bin:   0%|          | 0.00/1.93G [00:00<?, ?B/s]

pytorch_model-00008-of-00014.bin:   1%|          | 10.5M/1.93G [00:03<09:28, 3.38MB/s]

pytorch_model-00008-of-00014.bin:   4%|▍         | 83.9M/1.93G [00:04<01:22, 22.5MB/s]

pytorch_model-00008-of-00014.bin:  54%|█████▍    | 1.05G/1.93G [00:07<00:05, 173MB/s] 

pytorch_model-00008-of-00014.bin:  63%|██████▎   | 1.21G/1.93G [00:10<00:05, 134MB/s]
pytorch_model-00008-of-00014.bin: 100%|█████████▉| 1.93G/1.93G [00:10<00:00, 178MB/s]


Downloading shards:  57%|█████▋    | 8/14 [01:26<01:09, 11.63s/it]

pytorch_model-00009-of-00014.bin:   0%|          | 0.00/1.98G [00:00<?, ?B/s]

pytorch_model-00009-of-00014.bin:   1%|          | 10.5M/1.98G [00:04<15:08, 2.17MB/s]

pytorch_model-00009-of-00014.bin:   7%|▋         | 136M/1.98G [00:05<01:00, 30.3MB/s] 

pytorch_model-00009-of-00014.bin:  53%|█████▎    | 1.06G/1.98G [00:10<00:06, 132MB/s]

pytorch_model-00009-of-00014.bin:  70%|███████   | 1.39G/1.98G [00:11<00:03, 164MB/s]
pytorch_model-00009-of-00014.bin: 100%|█████████▉| 1.98G/1.98G [00:11<00:00, 166MB/s]


Downloading shards:  64%|██████▍   | 9/14 [01:38<00:59, 11.85s/it]

pytorch_model-00010-of-00014.bin:   0%|          | 0.00/1.89G [00:00<?, ?B/s]

pytorch_model-00010-of-00014.bin:   1%|          | 10.5M/1.89G [00:04<13:52, 2.26MB/s]

pytorch_model-00010-of-00014.bin:  10%|▉         | 189M/1.89G [00:05<00:39, 43.4MB/s] 

pytorch_model-00010-of-00014.bin:  51%|█████     | 965M/1.89G [00:06<00:04, 227MB/s] 

pytorch_model-00010-of-00014.bin:  73%|███████▎  | 1.37G/1.89G [00:11<00:03, 143MB/s]
pytorch_model-00010-of-00014.bin: 100%|█████████▉| 1.89G/1.89G [00:11<00:00, 164MB/s]


Downloading shards:  71%|███████▏  | 10/14 [01:50<00:47, 11.85s/it]

pytorch_model-00011-of-00014.bin:   0%|          | 0.00/1.98G [00:00<?, ?B/s]

pytorch_model-00011-of-00014.bin:   1%|          | 10.5M/1.98G [00:02<09:01, 3.64MB/s]

pytorch_model-00011-of-00014.bin:   3%|▎         | 52.4M/1.98G [00:04<02:39, 12.1MB/s]

pytorch_model-00011-of-00014.bin:  34%|███▍      | 682M/1.98G [00:05<00:07, 170MB/s]  

pytorch_model-00011-of-00014.bin:  53%|█████▎    | 1.05G/1.98G [00:07<00:04, 211MB/s]

pytorch_model-00011-of-00014.bin:  68%|██████▊   | 1.35G/1.98G [00:11<00:05, 117MB/s]
pytorch_model-00011-of-00014.bin: 100%|█████████▉| 1.98G/1.98G [00:12<00:00, 162MB/s]


Downloading shards:  79%|███████▊  | 11/14 [02:03<00:36, 12.07s/it]

pytorch_model-00012-of-00014.bin:   0%|          | 0.00/1.93G [00:00<?, ?B/s]

pytorch_model-00012-of-00014.bin:   1%|          | 10.5M/1.93G [00:03<09:24, 3.41MB/s]

pytorch_model-00012-of-00014.bin:   2%|▏         | 41.9M/1.93G [00:04<02:36, 12.1MB/s]

pytorch_model-00012-of-00014.bin:  15%|█▌        | 294M/1.93G [00:05<00:19, 85.1MB/s] 