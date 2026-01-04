# Looper Box ONNX Models

Pre-trained ONNX models for Looper Box TTS (Chatterbox voice synthesis).

## Available Releases

| Release | Size | Description |
|---------|------|-------------|
| v0.1.0-q4 | ~1.5GB | Q4 quantized - smallest, good quality |
| v0.1.0-fp16 | ~2.2GB | FP16 - balanced quality/size |
| v0.1.0-fp32 | ~3.2GB | FP32 - best quality |

## Download

Download all model files from a release and place them in your models directory:

\\\
models/
└── chatterbox-onnx/
    ├── tokenizer.json
    └── onnx/
        ├── speech_encoder.onnx
        ├── speech_encoder.onnx_data
        ├── embed_tokens.onnx
        ├── embed_tokens.onnx_data
        ├── language_model.onnx
        ├── language_model.onnx_data
        ├── conditional_decoder.onnx
        └── conditional_decoder.onnx_data
\\\

## Source

Models are exported from [onnx-community/chatterbox-ONNX](https://huggingface.co/onnx-community/chatterbox-ONNX).

## License

See the source repository for model licensing terms.
