<p align="center">
  <img src="web_dist/muscriptor-logo-v2.png" alt="MuScriptor logo" width="300">
</p>

# ComfyUI-MuScriptor

[English](#english) | [Português](#português)

---

<a name="english"></a>

## English

**ComfyUI-MuScriptor** is a custom node extension for [ComfyUI](https://github.com/comfyanonymous/ComfyUI) that integrates [MuScriptor](https://github.com/muscriptor/muscriptor), a state-of-the-art multi-instrument music transcription model developed by [Kyutai](https://kyutai.org) and [Mirelo](https://www.mirelo.ai).

It transcribes multi-instrument audio (WAV, MP3, FLAC, etc.) into high-quality MIDI files directly inside your ComfyUI generation pipelines.

### 🌟 Key Features

- **Audio-to-MIDI Transcription**: Convert audio waveforms or audio files into multi-instrument MIDI.
- **ComfyUI Integration**: Connects seamlessly with ComfyUI's `AUDIO` output type or local audio files.
- **Model Sizes**: Supports `small` (103M), `medium` (307M, default), and `large` (1.4B) model variants.
- **Instrument Filtering**: Restrict transcription output to specific instrument groups (e.g. `acoustic_piano`, `electric_piano`, `chromatic_percussion`, `organ`,`acoustic_guitar`, `clean_electric_guitar`, `distorted_electric_guitar`, `acoustic_bass`, `electric_bass`, `violin`, `viola`,`cello`, `contrabass`, `orchestral_harp`, `timpani`, `string_ensemble`, `synth_strings`, `voice`, `orchestra_hit`, `trumpet`, `trombone`, `tuba`, `french_horn`, `brass_section`, `soprano_and_alto_sax`, `tenor_sax`, `baritone_sax`, `oboe`, `english_horn`, `bassoon`, `clarinet`, `flutes`, `synth_lead`, `synth_pad`, `drums`).
- **JSON Notes Output**: Returns both the generated `.mid` file path and a structured JSON array of decoded note events.
- **In-Memory Caching**: Automatic model caching for instantaneous execution on subsequent workflow runs.

---

### 🚀 Installation

#### 1. Clone into ComfyUI custom_nodes

Navigate to your ComfyUI `custom_nodes` directory and clone this repository:

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/martyyz-ai/ComfyUI-MuScriptor.git comfyui-muscriptor
```

#### 2. Install Requirements

Install dependencies in your ComfyUI environment:

```bash
pip install -r comfyui-muscriptor/requirements.txt
```

#### 3. HuggingFace Login (Required)

The model weights are hosted on [HuggingFace](https://huggingface.co/MuScriptor) and require accepting their license:

1. Accept the model license on the [muscriptor-medium HuggingFace page](https://huggingface.co/MuScriptor/muscriptor-medium).
2. Authenticate on your machine:
   ```bash
   export HF_TOKEN=hf_...
   ```
   Or run `hf auth login` in your terminal.

---

### 🎛️ ComfyUI Node Documentation

**Node Category**: `MuScriptor`

#### `MuScriptor Load Model`

Loads (and caches in RAM/VRAM) a MuScriptor model, either an auto-downloaded published variant or a local checkpoint of your own. Outputs a `MUSCRIPTOR_MODEL` that feeds into `MuScriptor Transcribe Audio to MIDI`. This decouples loading from transcription, so the same loaded model can feed multiple Transcribe nodes.

| Parameter      | Type     | Description                                                                                                                                                                                   |
| -------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `model_source` | `ENUM`   | Either `auto (download): small/medium/large` (fetched from HuggingFace and cached), or a local `.safetensors` file placed under `ComfyUI/models/muscriptor/`.                               |
| `device`       | `ENUM`   | Device target: `auto`, `cuda`, `cpu`, or `mps`.                                                                                                                                              |
| `dtype`        | `ENUM`   | Computation precision: `auto`, `float32`, `float16`, `bfloat16`.                                                                                                                             |

To use your own model: drop a `.safetensors` file into `ComfyUI/models/muscriptor/` (create the folder if it doesn't exist) and optionally place a matching `config.json` (with `dim`, `num_heads`, `num_layers`, `card`) next to it so the architecture is detected correctly. Restart ComfyUI (or refresh node definitions) so it shows up in the `model_source` dropdown.

**Output**: `muscriptor_model` (`MUSCRIPTOR_MODEL`)

#### `MuScriptor Transcribe Audio to MIDI`

#### Inputs:

| Parameter          | Type                            | Description                                                                              |
| ------------------ | -------------------------------- | ---------------------------------------------------------------------------------------- |
| `muscriptor_model`  | `MUSCRIPTOR_MODEL`               | Model loaded from a `MuScriptor Load Model` node.                                        |
| `audio`             | `AUDIO` _(optional)_             | ComfyUI standard `AUDIO` port. Takes priority if connected.                              |
| `audio_path`        | `STRING` _(optional)_            | Local file path to an audio file (WAV, MP3, FLAC, etc.).                                 |
| `use_sampling`      | `BOOLEAN`                        | Use temperature sampling instead of greedy decoding (default: `False`).                  |
| `temperature`     | `FLOAT`               | Sampling temperature (0.0 to 2.0).                                                       |
| `cfg_coef`        | `FLOAT`               | Classifier-free guidance coefficient (default: `1.0`).                                   |
| `beam_size`       | `INT`                 | Beam search width (`1` = greedy/sampling, `≥2` = beam search).                           |
| `prelude_forcing` | `BOOLEAN`             | Teacher-force tie section across chunk boundaries for optimal quality (default: `True`). |
| `strict_eos`      | `BOOLEAN`             | Raise an error if a chunk fails to emit EOS within budget (default: `False`).            |
| `filename_prefix` | `STRING`              | Output MIDI filename prefix (default: `muscriptor_transcription`).                       |
| `instruments`     | `STRING`              | Optional comma-separated or multiline list of allowed instrument names.                  |

#### Outputs:

| Output       | Type     | Description                                                                                           |
| ------------ | -------- | ----------------------------------------------------------------------------------------------------- |
| `midi_path`  | `STRING` | Absolute file path to the saved `.mid` file in ComfyUI's `output` directory.                          |
| `notes_json` | `STRING` | JSON string containing an array of all decoded note events (pitch, start_time, end_time, instrument). |

---

---

<a name="português"></a>

## Português

**ComfyUI-MuScriptor** é uma extensão de nó customizado para o [ComfyUI](https://github.comfyanonymous/ComfyUI) que integra o [MuScriptor](https://github.com/muscriptor/muscriptor), um modelo de transcrição musical de última geração desenvolvido por [Kyutai](https://kyutai.org) e [Mirelo](https://www.mirelo.ai).

Ele transcreve áudio de múltiplos instrumentos (WAV, MP3, FLAC, etc.) diretamente em arquivos MIDI de alta qualidade dentro dos seus fluxos de trabalho (workflows) no ComfyUI.

### 🌟 Funcionalidades Principais

- **Transcrição de Áudio para MIDI**: Converta sinais de áudio ou arquivos locais em arquivos MIDI multi-instrumentos.
- **Integração Total com ComfyUI**: Funciona com saídas do tipo `AUDIO` do ComfyUI ou com caminhos de arquivos locais.
- **Variantes de Modelo**: Suporta os modelos `small` (103M), `medium` (307M, padrão) e `large` (1.4B).
- **Filtro de Instrumentos**: Restrinja a transcrição a instrumentos específicos (ex: `acoustic_piano`, `electric_piano`, `chromatic_percussion`, `organ`,`acoustic_guitar`, `clean_electric_guitar`, `distorted_electric_guitar`, `acoustic_bass`, `electric_bass`, `violin`, `viola`,`cello`, `contrabass`, `orchestral_harp`, `timpani`, `string_ensemble`, `synth_strings`, `voice`, `orchestra_hit`, `trumpet`, `trombone`, `tuba`, `french_horn`, `brass_section`, `soprano_and_alto_sax`, `tenor_sax`, `baritone_sax`, `oboe`, `english_horn`, `bassoon`, `clarinet`, `flutes`, `synth_lead`, `synth_pad`, `drums`).
- **Saída de Notas em JSON**: Retorna tanto o caminho do arquivo `.mid` salvo quanto uma lista estruturada de notas em formato JSON.
- **Cache em Memória**: Carregamento automático do modelo em RAM/VRAM para execuções instantâneas em execuções subsequentes.

---

### 🚀 Instalação

#### 1. Clonar na pasta custom_nodes

Navegue até a pasta `custom_nodes` da sua instalação do ComfyUI e clone este repositório:

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/martyyz-ai/ComfyUI-MuScriptor.git comfyui-muscriptor
```

#### 2. Instalar Requisitos

Instale as dependências no seu ambiente Python do ComfyUI:

```bash
pip install -r comfyui-muscriptor/requirements.txt
```

#### 3. Autenticação HuggingFace (Obrigatório)

Os pesos dos modelos estão hospedados no [HuggingFace](https://huggingface.co/MuScriptor) e exigem aceitar os termos de uso:

1. Aceite a licença do modelo na [página do muscriptor-medium no HuggingFace](https://huggingface.co/MuScriptor/muscriptor-medium).
2. Autentique no seu sistema:
   ```bash
   export HF_TOKEN=hf_...
   ```
   Ou execute `hf auth login` no terminal.

---

### 🎛️ Documentação do Nó no ComfyUI

**Categoria do Nó**: `MuScriptor`

#### `MuScriptor Load Model`

Carrega (e mantém em cache na RAM/VRAM) um modelo MuScriptor, seja uma variante publicada com download automático, seja um checkpoint local seu. Gera um `MUSCRIPTOR_MODEL` que alimenta o nó `MuScriptor Transcribe Audio to MIDI`. Isso separa o carregamento da transcrição, permitindo que o mesmo modelo carregado alimente vários nós Transcribe.

| Parâmetro      | Tipo   | Descrição                                                                                                                                                              |
| -------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `model_source` | `ENUM` | `auto (download): small/medium/large` (baixado do HuggingFace e armazenado em cache) ou um arquivo `.safetensors` local em `ComfyUI/models/muscriptor/`.             |
| `device`       | `ENUM` | Dispositivo de execução: `auto`, `cuda`, `cpu` ou `mps`.                                                                                                             |
| `dtype`        | `ENUM` | Precisão numérica: `auto`, `float32`, `float16`, `bfloat16`.                                                                                                         |

Para usar seu próprio modelo: coloque um arquivo `.safetensors` em `ComfyUI/models/muscriptor/` (crie a pasta se não existir) e, opcionalmente, um `config.json` correspondente (com `dim`, `num_heads`, `num_layers`, `card`) ao lado dele para que a arquitetura seja detectada corretamente. Reinicie o ComfyUI (ou atualize as definições de nós) para que apareça no menu `model_source`.

**Saída**: `muscriptor_model` (`MUSCRIPTOR_MODEL`)

#### `MuScriptor Transcribe Audio to MIDI`

#### Entradas (Inputs):

| Parâmetro          | Tipo                   | Descrição                                                                             |
| ------------------- | ---------------------- | ------------------------------------------------------------------------------------- |
| `muscriptor_model`  | `MUSCRIPTOR_MODEL`      | Modelo carregado por um nó `MuScriptor Load Model`.                                   |
| `audio`             | `AUDIO` _(opcional)_    | Porta padrão de áudio do ComfyUI. Tem prioridade se conectada.                        |
| `audio_path`        | `STRING` _(opcional)_   | Caminho local para um arquivo de áudio (WAV, MP3, FLAC, etc.).                        |
| `use_sampling`      | `BOOLEAN`               | Usar amostragem por temperatura em vez de decodificação gulosa (padrão: `False`).     |
| `temperature`     | `FLOAT`               | Temperatura da amostragem (0.0 a 2.0).                                                |
| `cfg_coef`        | `FLOAT`               | Coeficiente do Classifier-Free Guidance (padrão: `1.0`).                              |
| `beam_size`       | `INT`                 | Largura da busca por feixe (Beam Search) (`1` = guloso, `≥2` = busca por feixe).      |
| `prelude_forcing` | `BOOLEAN`             | Forçamento do prólogo de ligação entre blocos para qualidade máxima (padrão: `True`). |
| `strict_eos`      | `BOOLEAN`             | Emitir erro caso um bloco não emita EOS no orçamento (padrão: `False`).               |
| `filename_prefix` | `STRING`              | Prefixo do arquivo MIDI de saída (padrão: `muscriptor_transcription`).                |
| `instruments`     | `STRING`              | Lista opcional de nomes de instrumentos permitidos (separados por vírgula ou linha).  |

#### Saídas (Outputs):

| Saída        | Tipo     | Descrição                                                                                                 |
| ------------ | -------- | --------------------------------------------------------------------------------------------------------- |
| `midi_path`  | `STRING` | Caminho absoluto para o arquivo `.mid` salvo na pasta `output` do ComfyUI.                                |
| `notes_json` | `STRING` | String JSON contendo um array com todas as notas decodificadas (pitch, start_time, end_time, instrument). |

---

## License

MIT License
