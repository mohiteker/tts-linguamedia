# install
   74  tar xfv tts-mozilla.tar.gz
   75  sudo tar xfv tts-mozilla.tar.gz
   76  ll
   77  sudo chown mohiteker:mohiteker -R tts-mozilla
   78  cd tts-mozilla/
   79  ls
   80  ll
   81  nano INSTALL.md
   82  nano uv.lock
   83  nano pyproject.toml
   84  uv pip install --python 3.8
   85  uv pip install --python 3.8 -r requirements.txt
   86  uv venv
   87  uv pip install --python 3.8 -r requirements.txt
   88  python
   89  python version
   90  pyenv version
   91  python -m pip list
   92  pip
   93  pip list python
   94  clear
   95  pip list python
   96  uv pip install "numpy>=1.20,<2.0"
   97  uv pip install "cython==0.29.36"
   98  uv pip install --no-binary=:all: pyworld==0.3.5
   99  pip list python
#  100  uv pip install --python 3.8 -r requirements.txt
  101  nano pyproject.toml
  102  nano requirements.txt
  103  uv pip install --python 3.8 -r requirements.txt
  104  ll
  105  make
  106  make deps
  107  make
#  108  uv pip install --python 3.8 -e .
  109  nano INSTALL.md
  110  ll
  111  uv python
  112  uv python run
  113  uv python run setup.py
  114  ll
  115  uv run setup.py
  116  pip run setup.py
  117  python
  118  python run setup.py
  119  python3 run setup.py
  120  ll
  121  nano README.md
  122  cd TTS
  123  ls
  124  ll
  125  cd bin/
  126  ls
  127  ll
  128  uv run synthesize.py
  129  pip
  130  python --help
  131  tts
  132  clear
  133  tts-server
  134  tts-server --help
  135  clear
  136  tts --list_models
  137  clll
  138  ll
  139  uv run synthesize.py --python
  140  uv run
  141  uv run tts
  142  uv run
  143  uv run python3.8
  144  uv python pin 3.8
  145  uv run synthesize.py
  146  uv pip uninstall protoc
  147  uv remove protoc
  148  uv pip install protobuf==3.20.3
  149  tts
  150  cd ..
  151  ll
  152  cd ..
  153  ls
  154  ll
  155  nano INSTALL.md
  156  python - <<EOF
import google.protobuf
print(google.protobuf.__version__)
EOF

  157  nano INSTALL.md
  158  clear
  159  ll
  160  cd notebooks/
  161  ls
  162  uv pip install jypterlab
  163  uv pip install jupyterlab
  164  ls
  165  ll
  166  cd cd dataset_analysis/
  167  cd dataset_analysis/
  168  ls
  169  ll
  170  cd ..
  171  ls
  172  ll
  173  cd ..
  174  ls
  175  ll
  176  clear
  177  ll
  178  nano requirements.txt
  179  tts-server
  180  tts --list_models
  181  nano INSTALL.md
  182  clear
  183  ll
  184  clear
  185  ll
  186  python TTS/server/server.py
  187  python TTS/server/server.py --list_models
  188  python TTS

# running
python TTS/server/server.py \
	--model_name tts_models/en/ljspeech/tacotron2-DCA \ 
	--vocoder_name vocoder_models/en/ljspeech/mulitband-melgan

# run a custom module TTS and voice voicecoder
$ tts --text "Text for TTS" 	--model_path path/to/model.pth --config_path path/to/config.json \
				--out_path output/path/speech.wav \
    				--vocoder_path path/to/vocoder.pth --vocoder_config_path path/to/vocoder_config.json

$ tts --text "Testando TTS" 	--model_path  "home/mohiteker/.local/share/tts/tts_models--pt--cv--vits/model_file.pth.tar" \
				--config_path "home/mohiteker/.local/share/tts/tts_models--pt--cv--vits/config.json" --out_path ./speech.wav

#install espeak
    super().__init__(
  File "/srv/tts-mozilla/.venv/lib/python3.8/site-packages/phonemizer/backend/base.py", line 77, in __init__
    raise RuntimeError(  # pragma: nocover
RuntimeError: espeak not installed on your system
127.0.0.1 - - [15/Dec/2025 08:47:09] "GET /api/tts?text=Im%20a%20sun HTTP/1.1" 500 -
 > Model input: Im a sun
 > Text splitted to sentences.
['Im a sun']
 > Processing time: 1.2680890560150146
 > Real-time factor: 1.020189860082132
127.0.0.1 - - [15/Dec/2025 08:52:11] "GET /api/tts?text=Im%20a%20sun HTTP/1.1" 200 -
127.0.0.1 - - [15/Dec/2025 08:52:12] "GET /favicon.ico HTTP/1.1" 404 -
 > Model input: Bom dia
 > Text splitted to sentences.
['Bom dia']
 > Processing time: 1.186018705368042
 > Real-time factor: 0.5030723386689236
127.0.0.1 - - [15/Dec/2025 08:52:27] "GET /api/tts?text=Bom%20dia HTTP/1.1" 200 -
 > Model input: Atencao
 > Text splitted to sentences.
['Atencao']
 > Processing time: 1.137805461883545
 > Real-time factor: 0.8231171402405566
127.0.0.1 - - [15/Dec/2025 08:52:36] "GET /api/tts?text=Atencao HTTP/1.1" 200 -

#error espeak
27.0.0.1 - - [15/Dec/2025 08:46:30] "GET /api/tts?text=Morning HTTP/1.1" 500 -
 > Model input: Im a sun
 > Text splitted to sentences.
['Im a sun']
[2025-12-15 08:47:09,095] ERROR in app: Exception on /api/tts [GET]
Traceback (most recent call last):
  File "/srv/tts-mozilla/.venv/lib/python3.8/site-packages/flask/app.py", line 1473, in wsgi_app
    response = self.full_dispatch_request()
  File "/srv/tts-mozilla/.venv/lib/python3.8/site-packages/flask/app.py", line 882, in full_dispatch_request
    rv = self.handle_user_exception(e)
  File "/srv/tts-mozilla/.venv/lib/python3.8/site-packages/flask/app.py", line 880, in full_dispatch_request
    rv = self.dispatch_request()
  File "/srv/tts-mozilla/.venv/lib/python3.8/site-packages/flask/app.py", line 865, in dispatch_request
    return self.ensure_sync(self.view_functions[rule.endpoint])(**view_args)  # type: ignore[no-any-return]
  File "TTS/server/server.py", line 105, in tts
    wavs = synthesizer.tts(text)
  File "/srv/tts-mozilla/TTS/utils/synthesizer.py", line 124, in tts
    waveform, _, _, mel_postnet_spec, _, _ = synthesis(
  File "/srv/tts-mozilla/TTS/tts/utils/synthesis.py", line 235, in synthesis
    inputs = text_to_seqvec(text, CONFIG)
  File "/srv/tts-mozilla/TTS/tts/utils/synthesis.py", line 15, in text_to_seqvec
    phoneme_to_sequence(text, text_cleaner, CONFIG.phoneme_language,
  File "/srv/tts-mozilla/TTS/tts/utils/text/__init__.py", line 87, in phoneme_to_sequence
    to_phonemes = text2phone(clean_text, language)
  File "/srv/tts-mozilla/TTS/tts/utils/text/__init__.py", line 50, in text2phone
    ph = phonemize(text, separator=seperator, strip=False, njobs=1, backend='espeak', language=language, preserve_punctuation=True, language_switch='remove-flags')
  File "/srv/tts-mozilla/.venv/lib/python3.8/site-packages/phonemizer/phonemize.py", line 206, in phonemize
    phonemizer = BACKENDS[backend](
  File "/srv/tts-mozilla/.venv/lib/python3.8/site-packages/phonemizer/backend/espeak/espeak.py", line 45, in __init__
    super().__init__(
  File "/srv/tts-mozilla/.venv/lib/python3.8/site-packages/phonemizer/backend/espeak/base.py", line 39, in __init__
    super().__init__(
  File "/srv/tts-mozilla/.venv/lib/python3.8/site-packages/phonemizer/backend/base.py", line 77, in __init__
    raise RuntimeError(  # pragma: nocover
RuntimeError: espeak not installed on your system
127.0.0.1 - - [15/Dec/2025 08:47:09] "GET /api/tts?text=Im%20a%20sun HTTP/1.1" 500 -

#running model | tts_models/pt/ljspeech/tacotron2-DCA
(tts-mozilla) mohiteker@deepmind:/srv/tts-mozilla$ python TTS/server/server.py --list_models
2025-12-15 08:36:36.650274: W tensorflow/stream_executor/platform/default/dso_loader.cc:59] Could not load dynamic library 'libcudart.so.10.1'; dlerror: libcudart.so.10.1: cannot open shared object file: No such file or directory
2025-12-15 08:36:36.650325: I tensorflow/stream_executor/cuda/cudart_stub.cc:29] Ignore above cudart dlerror if you do not have a GPU set up on your machine.
 Name format: type/language/dataset/model
 >: tts_models/en/ljspeech/glow-tts
 >: tts_models/en/ljspeech/tacotron2-DCA
 >: tts_models/en/ljspeech/speedy-speech-wn
 >: tts_models/es/mai/tacotron2-DDC
 >: tts_models/fr/mai/tacotron2-DDC
 >: vocoder_models/universal/libri-tts/wavegrad
 >: vocoder_models/universal/libri-tts/fullband-melgan
 >: vocoder_models/en/ljspeech/mulitband-melgan
(tts-mozilla) mohiteker@deepmind:/srv/tts-mozilla$ python TTS/server/server.py  --model_name tts_models/en/ljspeech/tacotron2-DCA --vocoder_name vocoder_models/en/ljspeech/mulitband-melgan
2025-12-15 08:38:26.864188: W tensorflow/stream_executor/platform/default/dso_loader.cc:59] Could not load dynamic library 'libcudart.so.10.1'; dlerror: libcudart.so.10.1: cannot open shared object file: No such file or directory
2025-12-15 08:38:26.864258: I tensorflow/stream_executor/cuda/cudart_stub.cc:29] Ignore above cudart dlerror if you do not have a GPU set up on your machine.
 > Downloading model to /home/mohiteker/.local/share/tts/tts_models--en--ljspeech--tacotron2-DCA
Downloading...
From (original): https://drive.google.com/uc?id=1CFoPDQBnhfBFu2Gc0TBSJn8o-TuNKQn7
From (redirected): https://drive.google.com/uc?id=1CFoPDQBnhfBFu2Gc0TBSJn8o-TuNKQn7&confirm=t&uuid=b0fcfe49-2d09-4677-bde7-355165e33aa2
To: /home/mohiteker/.local/share/tts/
tts_models--en--ljspeech--tacotron2-DCA/model_file.pth.tar
100%|████████████████████████████████████████| 339M/339M [02:26<00:00, 2.32MB/s]
Downloading...
From: https://drive.google.com/uc?id=1lWSscNfKet1zZSJCNirOn7v9bigUZ8C1
To: /home/mohiteker/.local/share/tts/tts_models--en--ljspeech--tacotron2-DCA/config.json
100%|█████████████████████████████████████████| 11.7k/11.7k [00:00<00:00, 1.97MB/s]
Downloading...
From: https://drive.google.com/uc?id=1qevpGRVHPmzfiRBNuugLMX62x1k7B5vK
To: /home/mohiteker/.local/share/tts/tts_models--en--ljspeech--tacotron2-DCA/scale_stats.npy
100%|██████████████████████████████████████████| 10.5k/10.5k [00:00<00:00, 889kB/s]
 > Downloading model to /home/mohiteker/.local/share/tts/vocoder_models--en--ljspeech--mulitband-melgan
Downloading...
From: https://drive.google.com/uc?id=1Ty5DZdOc0F7OTGj9oJThYbL5iVu_2G0K
To: /home/mohiteker/.local/share/tts/vocoder_models--en--ljspeech--mulitband-melgan/model_file.pth.tar
100%|█████████████████████████████████████████| 82.8M/82.8M [00:31<00:00, 2.64MB/s]
Downloading...
From: https://drive.google.com/uc?id=1Rd0R_nRCrbjEdpOwq6XwZAktvugiBvmu
To: /home/mohiteker/.local/share/tts/vocoder_models--en--ljspeech--mulitband-melgan/config.json
100%|██████████████████████████████████████████| 6.76k/6.76k [00:00<00:00, 840kB/s]
Downloading...
From: https://drive.google.com/uc?id=11oY3Tv0kQtxK_JPgxrfesa99maVXHNxU
To: /home/mohiteker/.local/share/tts/vocoder_models--en--ljspeech--mulitband-melgan/scale_stats.npy
100%|█████████████████████████████████████████| 10.5k/10.5k [00:00<00:00, 4.17MB/s]
 > Setting up Audio Processor...
 | > sample_rate:22050
 | > resample:False
 | > num_mels:80
 | > min_level_db:-100
 | > frame_shift_ms:None
 | > frame_length_ms:None
 | > ref_level_db:20
 | > fft_size:1024
 | > power:1.5
 | > preemphasis:0.0
 | > griffin_lim_iters:60
 | > signal_norm:True
 | > symmetric_norm:True
 | > mel_fmin:50.0
 | > mel_fmax:7600.0
 | > spec_gain:1.0
 | > stft_pad_mode:reflect
 | > max_norm:4.0
 | > clip_norm:True
 | > do_trim_silence:True
 | > trim_db:60
 | > do_sound_norm:False
 | > stats_path:/home/mohiteker/.local/share/tts/tts_models--en--ljspeech--tacotron2-DCA/scale_stats.npy
 | > hop_length:256
 | > win_length:1024
 > Using model: Tacotron2
/srv/tts-mozilla/TTS/tts/models/tacotron_abstract.py:125: FutureWarning: You are using `torch.load` with `weights_only=False` (the current default value), which uses the default pickle module implicitly. It is possible to construct malicious pickle data which will execute arbitrary code during unpickling (See https://github.com/pytorch/pytorch/blob/main/SECURITY.md#untrusted-models for more details). In a future release, the default value for `weights_only` will be flipped to `True`. This limits the functions that could be executed during unpickling. Arbitrary objects will no longer be allowed to be loaded via this mode unless they are explicitly allowlisted by the user via `torch.serialization.add_safe_globals`. We recommend you start setting `weights_only=True` for any use case where you don't have full control of the loaded file. Please open an issue on GitHub for any issues related to this experimental feature.
  state = torch.load(checkpoint_path, map_location=torch.device('cpu'))
 > Setting up Audio Processor...
 | > sample_rate:22050
 | > resample:False
 | > num_mels:80
 | > min_level_db:-100
 | > frame_shift_ms:None
 | > frame_length_ms:None
 | > ref_level_db:0
 | > fft_size:1024
 | > power:None
 | > preemphasis:0.0
 | > griffin_lim_iters:None
 | > signal_norm:True
 | > symmetric_norm:True
 | > mel_fmin:50.0
 | > mel_fmax:7600.0
 | > spec_gain:1.0
 | > stft_pad_mode:reflect
 | > max_norm:4.0
 | > clip_norm:True
 | > do_trim_silence:True
 | > trim_db:60
 | > do_sound_norm:False
 | > stats_path:/home/mohiteker/.local/share/tts/vocoder_models--en--ljspeech--mulitband-melgan/scale_stats.npy
 | > hop_length:256
 | > win_length:1024
 > Generator Model: multiband_melgan_generator
/srv/tts-mozilla/.venv/lib/python3.8/site-packages/torch/nn/utils/weight_norm.py:134: FutureWarning: `torch.nn.utils.weight_norm` is deprecated in favor of `torch.nn.utils.parametrizations.weight_norm`.
  WeightNorm.apply(module, name, dim)
/srv/tts-mozilla/TTS/vocoder/models/melgan_generator.py:100: FutureWarning: You are using `torch.load` with `weights_only=False` (the current default value), which uses the default pickle module implicitly. It is possible to construct malicious pickle data which will execute arbitrary code during unpickling (See https://github.com/pytorch/pytorch/blob/main/SECURITY.md#untrusted-models for more details). In a future release, the default value for `weights_only` will be flipped to `True`. This limits the functions that could be executed during unpickling. Arbitrary objects will no longer be allowed to be loaded via this mode unless they are explicitly allowlisted by the user via `torch.serialization.add_safe_globals`. We recommend you start setting `weights_only=True` for any use case where you don't have full control of the loaded file. Please open an issue on GitHub for any issues related to this experimental feature.
  state = torch.load(checkpoint_path, map_location=torch.device('cpu'))
 * Serving Flask app 'server'
 * Debug mode: off
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on all addresses (0.0.0.0)
 * Running on http://127.0.0.1:5002
 * Running on http://172.30.12.128:5002
Press CTRL+C to quit

#
(tts-mozilla) mohiteker@deepmind:/srv/tts-mozilla/TTS/bin$ uv pip install protobuf==3.20.3
Using Python 3.8.20 environment at: /srv/tts-mozilla/.venv
Resolved 1 package in 705ms
Prepared 1 package in 428ms
Uninstalled 1 package in 8ms
Installed 1 package in 9ms
 - protobuf==5.29.5
 + protobuf==3.20.3
(tts-mozilla) mohiteker@deepmind:/srv/tts-mozilla/TTS/bin$ tts
2025-12-15 08:09:40.227986: W tensorflow/stream_executor/platform/default/dso_loader.cc:59] Could not load dynamic library 'libcudart.so.10.1'; dlerror: libcudart.so.10.1: cannot open shared object file: No such file or directory
2025-12-15 08:09:40.228050: I tensorflow/stream_executor/cuda/cudart_stub.cc:29] Ignore above cudart dlerror if you do not have a GPU set up on your machine.

#test
python - <<EOF
import google.protobuf
print(google.protobuf.__version__)
EOF

#
(tts-mozilla) mohiteker@deepmind:/srv/tts-mozilla$ tts --list_models
2025-12-15 08:20:51.544131: W tensorflow/stream_executor/platform/default/dso_loader.cc:59] Could not load dynamic library 'libcudart.so.10.1'; dlerror: libcudart.so.10.1: cannot open shared object file: No such file or directory
2025-12-15 08:20:51.544232: I tensorflow/stream_executor/cuda/cudart_stub.cc:29] Ignore above cudart dlerror if you do not have a GPU set up on your machine.
 Name format: type/language/dataset/model
 >: tts_models/en/ljspeech/glow-tts
 >: tts_models/en/ljspeech/tacotron2-DCA
 >: tts_models/en/ljspeech/speedy-speech-wn
 >: tts_models/es/mai/tacotron2-DDC
 >: tts_models/fr/mai/tacotron2-DDC
 >: vocoder_models/universal/libri-tts/wavegrad
 >: vocoder_models/universal/libri-tts/fullband-melgan
 >: vocoder_models/en/ljspeech/mulitband-melgan

#(tts-mozilla) mohiteker@deepmind:/srv/tts-mozilla$ nano pyproject.toml
(tts-mozilla) mohiteker@deepmind:/srv/tts-mozilla$ nano requirements.txt
(tts-mozilla) mohiteker@deepmind:/srv/tts-mozilla$ uv pip install --python 3.8 -r requirements.txt
Resolved 126 packages in 443ms
Prepared 14 packages in 13m 34s
Uninstalled 1 package in 63ms
Installed 125 packages in 429ms
 + absl-py==2.3.1
 + astroid==2.5
 + astunparse==1.6.3
 + attrs==25.3.0
 + audioread==3.0.1
 + babel==2.17.0
 + beautifulsoup4==4.14.3
 + blinker==1.8.2
 + bokeh==1.4.0
 + cachetools==5.5.2
 + cardboardlint==1.3.0
 + certifi==2025.11.12
 + cffi==1.17.1
 + charset-normalizer==3.4.4
 + click==8.1.8
 + csvw==3.7.0
 + cycler==0.12.1
 + decorator==5.2.1
 + dlinfo==1.2.1
 + filelock==3.16.1
 + flask==3.0.3
 + fonttools==4.57.0
 + fsspec==2025.3.0
 + gast==0.3.3
 + gdown==5.2.0
 + google-auth==2.43.0
 + google-auth-oauthlib==1.0.0
 + google-pasta==0.2.0
 + grpcio==1.70.0
 + h5py==2.10.0
 + idna==3.11
 + importlib-metadata==8.5.0
 + importlib-resources==6.4.5
 + inflect==7.4.0
 + isodate==0.7.2
 + isort==4.3.21
 + itsdangerous==2.2.0
 + jinja2==3.1.6
 + joblib==1.4.2
 + jsonschema==4.23.0
 + jsonschema-specifications==2023.12.1
 + keras-preprocessing==1.1.2
 + kiwisolver==1.4.7
 + language-tags==1.2.0
 + lazy-object-proxy==1.10.0
 + librosa==0.7.2
 + llvmlite==0.31.0
 + markdown==3.7
 + markupsafe==2.1.5
 + matplotlib==3.5.3
 + mccabe==0.6.1
 + more-itertools==10.5.0
 + mpmath==1.3.0
 + networkx==3.1
 + nose==1.3.7
 + numba==0.48.0
 - numpy==1.24.4
 + numpy==1.18.5
 + nvidia-cublas-cu12==12.1.3.1
 + nvidia-cuda-cupti-cu12==12.1.105
 + nvidia-cuda-nvrtc-cu12==12.1.105
 + nvidia-cuda-runtime-cu12==12.1.105
 + nvidia-cudnn-cu12==9.1.0.70
 + nvidia-cufft-cu12==11.0.2.54
 + nvidia-curand-cu12==10.3.2.106
 + nvidia-cusolver-cu12==11.4.5.107
 + nvidia-cusparse-cu12==12.1.0.106
 + nvidia-nccl-cu12==2.20.5
 + nvidia-nvjitlink-cu12==12.9.86
 + nvidia-nvtx-cu12==12.1.105
 + oauthlib==3.3.1
 + opt-einsum==3.4.0
 + packaging==25.0
 + phonemizer==3.3.0
 + pillow==10.4.0
 + pkgutil-resolve-name==1.3.10
 + protobuf==5.29.5
 + pyasn1==0.6.1
 + pyasn1-modules==0.4.2
 + pycparser==2.23
 + pylint==2.5.3
 + pyparsing==3.1.4
 + pysbd==0.3.4
 + pysocks==1.7.1
 + python-dateutil==2.9.0.post0
 + pytz==2025.2
 + pyyaml==6.0.3
 + rdflib==7.5.0
 + referencing==0.35.1
 + regex==2024.11.6
 + requests==2.32.4
 + requests-oauthlib==2.0.0
 + resampy==0.3.1
 + rfc3986==1.5.0
 + rpds-py==0.20.1
 + rsa==4.9.1
 + scikit-learn==1.3.2
 + scipy==1.9.3
 + segments==2.3.0
 + setuptools==75.3.2
 + six==1.17.0
 + soundfile==0.13.1
 + soupsieve==2.7
 + sympy==1.13.3
 + tensorboard==2.14.0
 + tensorboard-data-server==0.7.2
 + tensorboardx==2.6.2.2
 + tensorflow==2.3.1
 + tensorflow-estimator==2.3.0
 + termcolor==2.4.0
 + threadpoolctl==3.5.0
 + toml==0.10.2
 + torch==2.4.1
 + tornado==6.4.2
 + tqdm==4.67.1
 + triton==3.0.0
 + typeguard==4.4.0
 + typing-extensions==4.13.2
 + umap-learn==0.4.6
 + unidecode==0.4.20
 + uritemplate==4.1.1
 + urllib3==2.2.3
 + werkzeug==3.0.6
 + wheel==0.45.1
 + wrapt==1.12.1
 + zipp==3.20.2

(.venv) shifu@deepmind:/mnt/c/git/mohitek/ai/ext/tts-mozilla$ uv pip install tts
Resolved 155 packages in 1m 41s
      Built gruut-lang-de==2.0.1
      Built gruut-lang-es==2.0.1
      Built gruut-lang-en==2.0.1
      Built gruut-lang-fr==2.0.2
      Built unidic-lite==1.0.8
      Built jieba==0.42.1
      Built gruut-ipa==0.13.0
      Built umap-learn==0.5.1
      Built gruut==2.2.3
      Built bnunicodenormalizer==0.1.1
      Built docopt==0.6.2
      Built bnnumerizer==0.0.2
Prepared 92 packages in 2m 01s
░░░░░░░░░░░░░░░░░░░░ [0/155] Installing wheels...                                                                                                           warning: Failed to hardlink files; falling back to full copy. This may lead to degraded performance.
         If the cache and target directories are on different filesystems, hardlinking may not be supported.
         If this is intentional, set `export UV_LINK_MODE=copy` or use `--link-mode=copy` to suppress this warning.
Installed 155 packages in 4m 05s
 + accelerate==1.0.1
 + aiohappyeyeballs==2.4.4
 + aiohttp==3.10.11
 + aiosignal==1.3.1
 + annotated-types==0.7.0
 + anyascii==0.3.3
 + appdirs==1.4.4
 + async-timeout==5.0.1
 + attrs==25.3.0
 + audioread==3.0.1
 + babel==2.17.0
 + backports-zoneinfo==0.2.1
 + bangla==0.0.2
 + blinker==1.8.2
 + bnnumerizer==0.0.2
 + bnunicodenormalizer==0.1.1
 + certifi==2025.11.12
 + cffi==1.17.1
 + charset-normalizer==3.4.4
 + clean-fid==0.1.35
 + click==8.1.8
 + clip-anytorch==2.6.0
 + contourpy==1.1.1
 + coqpit==0.0.17
 + cycler==0.12.1
 + cython==0.29.28
 + dateparser==1.1.8
 + decorator==5.2.1
 + docopt==0.6.2
 + einops==0.8.1
 + eval-type-backport==0.3.1
 + filelock==3.16.1
 + flask==3.0.3
 + fonttools==4.57.0
 + frozenlist==1.5.0
 + fsspec==2025.3.0
 + ftfy==6.2.3
 + g2pkk==0.1.2
 + gitdb==4.0.12
 + gitpython==3.1.45
 + gruut==2.2.3
 + gruut-ipa==0.13.0
 + gruut-lang-de==2.0.1
 + gruut-lang-en==2.0.1
 + gruut-lang-es==2.0.1
 + gruut-lang-fr==2.0.2
 + hf-xet==1.2.0
 + huggingface-hub==0.36.0
 + idna==3.11
 + imageio==2.35.1
 + importlib-metadata==8.5.0
 + importlib-resources==6.4.5
 + inflect==5.6.0
 + itsdangerous==2.2.0
 + jamo==0.4.1
 + jieba==0.42.1
 + jinja2==3.1.6
 + joblib==1.4.2
 + jsonlines==1.2.0
 + jsonmerge==1.9.2
 + jsonschema==4.23.0
 + jsonschema-specifications==2023.12.1
 + k-diffusion==0.0.16
 + kiwisolver==1.4.7
 + kornia==0.7.3
 + kornia-rs==0.1.10
 + lazy-loader==0.4
 + librosa==0.10.0.post2
 + llvmlite==0.38.1
 + markupsafe==2.1.5
 + matplotlib==3.7.5
 + mecab-python3==1.0.5
 + mpmath==1.3.0
 + msgpack==1.1.1
 + multidict==6.1.0
 + networkx==2.8.8
 + nltk==3.9.1
 + num2words==0.5.14
 + numba==0.55.1
 + numpy==1.21.6
 + nvidia-cublas-cu12==12.1.3.1
 + nvidia-cuda-cupti-cu12==12.1.105
 + nvidia-cuda-nvrtc-cu12==12.1.105
 + nvidia-cuda-runtime-cu12==12.1.105
 + nvidia-cudnn-cu12==9.1.0.70
 + nvidia-cufft-cu12==11.0.2.54
 + nvidia-curand-cu12==10.3.2.106
 + nvidia-cusolver-cu12==11.4.5.107
 + nvidia-cusparse-cu12==12.1.0.106
 + nvidia-nccl-cu12==2.20.5
 + nvidia-nvjitlink-cu12==12.9.86
 + nvidia-nvtx-cu12==12.1.105
 + packaging==25.0
 + pandas==2.0.3
 + pillow==10.4.0
 + pkgutil-resolve-name==1.3.10
 + platformdirs==4.3.6
 + pooch==1.6.0
 + propcache==0.2.0
 + protobuf==3.19.6
 + psutil==7.1.3
 + pycparser==2.23
 + pydantic==2.10.6
 + pydantic-core==2.27.2
 + pynndescent==0.5.13
 + pyparsing==3.1.4
 + pypinyin==0.55.0
 + pysbd==0.3.4
 + python-crfsuite==0.9.11
 + python-dateutil==2.9.0.post0
 + pytz==2025.2
 + pywavelets==1.4.1
 + pyyaml==6.0.3
 + referencing==0.35.1
 + regex==2024.11.6
 + requests==2.32.4
 + resize-right==0.0.2
 + rpds-py==0.20.1
 + safetensors==0.5.3
 + scikit-image==0.21.0
 + scikit-learn==1.3.2
 + scipy==1.10.1
 + sentry-sdk==2.47.0
 + setuptools==75.3.2
 + six==1.17.0
 + smmap==5.0.2
 + soundfile==0.13.1
 + soxr==0.3.7
 + sympy==1.13.3
 + tensorboardx==2.6
 + threadpoolctl==3.5.0
 + tifffile==2023.7.10
 + tokenizers==0.20.3
 + torch==2.4.1
 + torchaudio==2.4.1
 + torchdiffeq==0.2.5
 + torchsde==0.2.6
 + torchvision==0.19.1
 + tqdm==4.67.1
 + trainer==0.0.20
 + trampoline==0.1.2
 + transformers==4.46.3
 + triton==3.0.0
 + tts==0.14.3
 + typing-extensions==4.13.2
 + tzdata==2025.2
 + tzlocal==5.2
 + umap-learn==0.5.1
 + unidic-lite==1.0.8
 + urllib3==2.2.3
 + wandb==0.23.1
 + wcwidth==0.2.14
 + werkzeug==3.0.6
 + yarl==1.15.2
 + zipp==3.20.2
