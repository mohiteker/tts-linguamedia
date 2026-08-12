#5 Configuratio use                                                                config.json
    "compute_input_seq_cache": false,  // if true, text sequences are computed before starting training. If phonemes are enabled, they are also computed at this stage.
    "use_noise_augment": true,

    // PATHS
#    "output_path": "../TTS/LJSpeech-1.1/train",

    // PHONEMES
#    "phoneme_cache_path": "../TTS/LJSpeech-1.1/Data/phoneme_cache/",  // phoneme computation is slow, therefore, it caches results in the given folder.
    "use_phonemes": true,           // use phonemes instead of raw characters. It is suggested for better pronounciation.
    "phoneme_language": "en-us",     // depending on your target language, pick one from  https://github.com/bootphon/phonemizer#languages

    // MULTI-SPEAKER and GST
    "use_speaker_embedding": false,      // use speaker embedding to enable multi-speaker learning.
    "use_gst": false,                               // use global style tokens
    "use_external_speaker_embedding_file": false, // if true, forces the model to use external embedding per sample instead of nn.embeddings, that is, it supports extern>
#    "external_speaker_embedding_file": "../TTS/LJSpeech-1.1/Data/speakers-vctk-en.json", // if not null and use_external_speaker_embedding_file is true, it is used to lo>
    "gst":      {                                       // gst parameter if gst is enabled
        "gst_style_input": null,        // Condition the style input either on a
                                        // -> wave file [path to wave] or
                                        // -> dictionary using the style tokens {'token1': 'value', 'token2': 'value'} example {"0": 0.15, "1": 0.15, "5": -0.15}
                                        // with the dictionary being len(dict) <= len(gst_style_tokens).
        "gst_embedding_dim": 512,
        "gst_num_heads": 4,
        "gst_style_tokens": 10,
        "gst_use_speaker_embedding": false
        },

    // DATASETS
    "datasets":   // List of datasets. They all merged and they get different speaker_ids.
        [
            {
                "name": "ljspeech",
#                "path": "../TTS/LJSpeech-1.1/",
                "meta_file_train": "metadata.csv", // for vtck if list, ignore speakers id in list for train, its useful for test cloning with new speakers
                "meta_file_val": null
            }
        ]
}

#4 Training  a sintetization model of 9 files (Ajusted) using tacotron
(tts-mozilla) mohiteker@deepmind:/srv/tts-mozilla/TTS$ CUDA_VISIBLE_DEVICES='0' python tts/bin/train_tacotron.py --config_path tts/configs/config.json
2026-08-12 00:43:21.907911: W tensorflow/stream_executor/platform/default/dso_loader.cc:59] Could not load dynamic library 'libcudart.so.10.1'; dlerror: libcudart.so.10.1: cannot open shared object file: No such file or directory; LD_LIBRARY_PATH: :/srv/mosesdecoder/tools/boost_1_64_0/stage/lib:/srv/mosesdecoder/nplm/lib:/usr/local/irstlm/lib:/srv/mosesdecoder/tools/OxLM/lib
2026-08-12 00:43:21.907975: I tensorflow/stream_executor/cuda/cudart_stub.cc:29] Ignore above cudart dlerror if you do not have a GPU set up on your machine.
 > Using CUDA:  False
 > Number of GPUs:  0
   >  Mixed precision mode is ON
 > Git Hash: e9e0784
 > Experiment folder: ../TTS/LJSpeech-1.1/train/ljspeech-ddc-August-12-2026_12+43AM-e9e0784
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
 | > stats_path:../TTS/LJSpeech-1.1/Data/scale_stats.npy
 | > hop_length:256
 | > win_length:1024
 | > Found 9 files in /srv/tts-mozilla/TTS/LJSpeech-1.1
 > Using model: Tacotron2
tts/bin/train_tacotron.py:524: FutureWarning: `torch.cuda.amp.GradScaler(args...)` is deprecated. Please use `torch.amp.GradScaler('cuda', args...)` instead.
  scaler = torch.cuda.amp.GradScaler() if c.mixed_precision else None
/srv/tts-mozilla/.venv/lib/python3.8/site-packages/torch/amp/grad_scaler.py:132: UserWarning: torch.cuda.amp.GradScaler is enabled, but CUDA is not available.  Disabling.
  warnings.warn(
tts/bin/train_tacotron.py:525: FutureWarning: `torch.cuda.amp.GradScaler(args...)` is deprecated. Please use `torch.amp.GradScaler('cuda', args...)` instead.
  scaler_st = torch.cuda.amp.GradScaler() if c.mixed_precision and c.separate_stopnet else None

 > Model has 47914548 parameters

 > DataLoader initialization
 | > Use phonemes: True
   | > phoneme language: en-us
 | > Number of instances : 8
 | > Max length sequence: 169
 | > Min length sequence: 59
 | > Avg length sequence: 110.375
 | > Num. instances discarded by max-min (max=153, min=6) seq limits: 1
 | > Batch group size: 128.

 > EPOCH: 0/1000

 > Number of output frames: 7

 > TRAINING (2026-08-12 00:43:36)
tts/bin/train_tacotron.py:162: FutureWarning: `torch.cuda.amp.autocast(args...)` is deprecated. Please use `torch.amp.autocast('cuda', args...)` instead.
  with torch.cuda.amp.autocast(enabled=c.mixed_precision):
/srv/tts-mozilla/.venv/lib/python3.8/site-packages/torch/amp/autocast_mode.py:265: UserWarning: User provided device_type of 'cuda', but CUDA is not available. Disabling
  warnings.warn(
/srv/tts-mozilla/.venv/lib/python3.8/site-packages/torch/functional.py:513: UserWarning: torch.meshgrid: in an upcoming release, it will be required to pass the indexing argument. (Triggered internally at ../aten/src/ATen/native/TensorShape.cpp:3609.)
  return _VF.meshgrid(tensors, **kwargs)  # type: ignore[attr-defined]

   --> TRAIN PERFORMACE -- EPOCH TIME: 12.62 sec -- GLOBAL_STEP: 1
     | > avg_decoder_loss: 0.98102
     | > avg_postnet_loss: 3.12603
     | > avg_stopnet_loss: 0.72795
     | > avg_decoder_coarse_loss: 0.98190
     | > avg_decoder_ddc_loss: 0.00179
     | > avg_ga_loss: 0.00304
     | > avg_decoder_diff_spec_loss: 0.14481
     | > avg_postnet_diff_spec_loss: 4.43608
     | > avg_decoder_ssim_loss: 0.69912
     | > avg_postnet_ssim_loss: 0.69552
     | > avg_loss: 3.27296
     | > avg_align_error: 0.99207
     | > avg_loader_time: 7.23350
     | > avg_step_time: 12.61955

 > EVALUATION

  --> EVAL PERFORMANCE
     | > avg_decoder_loss: 0.95341 (+0.00000)
     | > avg_postnet_loss: 0.95361 (+0.00000)
     | > avg_stopnet_loss: 0.78295 (+0.00000)
     | > avg_decoder_coarse_loss: 0.95372 (+0.00000)
     | > avg_decoder_ddc_loss: 0.00032 (+0.00000)
     | > avg_ga_loss: 0.00323 (+0.00000)
     | > avg_decoder_diff_spec_loss: 0.13973 (+0.00000)
     | > avg_postnet_diff_spec_loss: 0.13973 (+0.00000)
     | > avg_decoder_ssim_loss: 0.99739 (+0.00000)
     | > avg_postnet_ssim_loss: 0.99738 (+0.00000)
     | > avg_loss: 1.77685 (+0.00000)
     | > avg_align_error: 0.98953 (+0.00000)

 >> BEST MODEL : ../TTS/LJSpeech-1.1/train/ljspeech-ddc-August-12-2026_12+43AM-e9e0784/best_model.pth.tar

 > EPOCH: 1/1000

 > Number of output frames: 5

 > TRAINING (2026-08-12 00:44:03)

#3 Forcing creation of statics of wave files
(tts-mozilla) mohiteker@deepmind:/srv/tts-mozilla/TTS$ CUDA_VISIBLE_DEVICES='0' python tts/bin/compute_statistics.py --out_path LJSpeech-1.1/Data/scale_stats --config_path tts/configs/config.json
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
 | > signal_norm:False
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
 | > stats_path:None
 | > hop_length:256
 | > win_length:1024
 | > Found 9 files in /srv/tts-mozilla/TTS/LJSpeech-1.1
 > There are 8 files.
100%|█████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 8/8 [00:00<00:00, 29.49it/s]
 > Avg mel spec mean: -2.395824432373047
 > Avg mel spec scale: 0.7948979139328003
 > Avg linear spec mean: -1.6517510414123535
 > Avg lienar spec scale: 0.8941931128501892
# > stats saved to LJSpeech-1.1/Data/scale_stats


#2 adding output param to execute sucessfully
(tts-mozilla) mohiteker@deepmind:/srv/tts-mozilla/TTS$ CUDA_VISIBLE_DEVICES='0' python tts/bin/compute_statistics.py --out_path LJSpeech-1.1/train --config_
path tts/configs/config.json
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
 | > signal_norm:False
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
 | > stats_path:None
 | > hop_length:256
 | > win_length:1024
 | > Found 9 files in /srv/tts-mozilla/TTS/LJSpeech-1.1
 > There are 8 files.
100%|█████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 8/8 [00:00<00:00, 25.60it/s]
 > Avg mel spec mean: -2.395824432373047
 > Avg mel spec scale: 0.7948979139328003
 > Avg linear spec mean: -1.6517510414123535
 > Avg lienar spec scale: 0.8941931128501892
 > stats saved to LJSpeech-1.1/train


#1 modifing the file ;;/srv/tts-mozilla/TTS/tts/utils/generic_utils.py''
(tts-mozilla) mohiteker@deepmind:/srv/tts-mozilla/TTS$ CUDA_VISIBLE_DEVICES='0' python tts/bin/compute_statistics.py --config_path tts/configs/config.json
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
 | > signal_norm:False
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
 | > stats_path:None
 | > hop_length:256
 | > win_length:1024
 | > Found 9 files in /srv/tts-mozilla/TTS/LJSpeech-1.1
 > There are 8 files.
100%|█████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 8/8 [00:00<00:00, 23.35it/s]
 > Avg mel spec mean: -2.395824432373047
 > Avg mel spec scale: 0.7948979139328003
 > Avg linear spec mean: -1.6517510414123535
 > Avg lienar spec scale: 0.8941931128501892
Traceback (most recent call last):
  File "tts/bin/compute_statistics.py", line 90, in <module>
    main()
  File "tts/bin/compute_statistics.py", line 85, in main
    np.save(output_file_path, stats, allow_pickle=True)
  File "<__array_function__ internals>", line 5, in save
  File "/srv/tts-mozilla/.venv/lib/python3.8/site-packages/numpy/lib/npyio.py", line 538, in save
    file = os_fspath(file)
TypeError: expected str, bytes or os.PathLike object, not NoneType
(tts-mozilla) mohiteker@deepmind:/srv/tts-mozilla/TTS$
