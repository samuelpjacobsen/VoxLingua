# VoxLingua

Documentação linguística acelerada com machine learning.

O objetivo é acelerar a documentação de línguas pouco registradas. A partir de gravações de fala (áudio e vídeo dos lábios), o sistema geraria uma documentação inicial, com padrões sonoros, possíveis fonemas e estruturas da língua, como ponto de partida para linguistas. O resultado automático não substitui linguistas nem falantes, que precisam validá-lo.

## Estado atual

O repositório é um esqueleto escrito em março de 2025. As classes e os métodos existem, mas não fazem o trabalho que o nome diz: quase todos só imprimem uma mensagem e devolvem um valor vazio. Não há modelo, dado, teste nem pacote instalável.

Em dezembro de 2026, o rumo passou a ser uma medição aberta de tradução automática do português para línguas indígenas do Brasil.

## O que existe

O código fica em `src/voxlingua/`, dividido em três etapas: coleta, pré-processamento e modelos.

| Arquivo | O que faz hoje |
|---|---|
| `src/voxlingua/data_collection/audio_capture.py` | `AudioCapture`: `start_recording` e `stop_recording` só imprimem uma mensagem. Não grava áudio. |
| `src/voxlingua/data_collection/visual_capture.py` | `VisualCapture`: `start_capture` e `stop_capture` só imprimem uma mensagem. Não abre a câmera. |
| `src/voxlingua/data_collection/multimodal_sync.py` | `MultimodalCapture`: cria um id de sessão e chama as duas classes acima. |
| `src/voxlingua/preprocessing/audio_processing.py` | `AudioProcessor`: `load_audio` devolve `None` no lugar do áudio; `normalize_audio` devolve o áudio sem mudança. |
| `src/voxlingua/models/phoneme_clustering.py` | `PhonemeClusterer`: `segment_audio` devolve listas vazias; `fit` só guarda o número de clusters. |
| `src/voxlingua/models/phoneme_distinction.py` | `PhonemeDistinctionAnalyzer`: `analyze_minimal_pairs` e `detect_phonemes` devolvem dicionários vazios. |
| `src/voxlingua/__init__.py` e os `__init__.py` das pastas | Docstrings; o principal define a versão `0.1.0`. O de `data_collection` exporta as três classes de captura. |
| `src/voxlingua/data_collection/README.md` | Só o título. |
| `requirements.txt` | Lista 11 bibliotecas (librosa, scikit-learn, opencv-python, mediapipe e outras). Dessas, o código só importa `numpy`, e não o usa. |
| `GITHUB_ISSUE.md` e `ISSUE_phoneme_distinction.md` | Rascunhos do texto da issue #2. |

## O que não foi implementado

- Nenhuma das funções faz o que o nome diz: gravar áudio e vídeo, carregar e normalizar áudio, segmentar, agrupar sons, analisar pares mínimos.
- Não há modelo treinado, conjunto de dados, notebook nem teste.
- Não há pacote instalável: sem `setup.py` nem `pyproject.toml`, o `pip install -e .` falha. Também não há linha de comando nem script.

## Fone e fonema

A [issue #2](https://github.com/samuelpjacobsen/VoxLingua/issues/2) registra a ideia central da parte de modelos. Fones são todos os sons pronunciados numa língua. Fonemas são os sons que, quando trocados, mudam o sentido de uma palavra: /p/ e /b/ são fonemas distintos em português porque "pata" e "bata" são palavras diferentes. Sons diferentes que não mudam o sentido são alofones.

Por isso, decidir o que é fonema exige comparar pares mínimos e saber o significado de cada palavra, não só o áudio. O método `detect_phonemes` de `PhonemeDistinctionAnalyzer` já recebe os significados como parâmetro, mas ainda não faz a análise.

## Referências

- Stephen Beale (2012). [Documenting Endangered Languages with Linguist's Assistant](https://hdl.handle.net/10125/4500). *Language Documentation & Conservation* 6: 104–134.
- Alexei Baevski, Alexis Conneau e Michael Auli (2020). [Wav2vec 2.0: Learning the structure of speech from raw audio](https://ai.meta.com/blog/wav2vec-20-learning-the-structure-of-speech-from-raw-audio/). Blog da Meta AI.

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE).
