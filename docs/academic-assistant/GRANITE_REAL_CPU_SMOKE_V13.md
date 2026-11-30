# JAAM-AI v0.13 — smoke com Granite GGUF REAL em CI Linux/CPU

Estado: CANDIDATE_ONLY / G0_G2_PENDING / P004_DENY / FULL45_NO_GO / GUI_WINDOWS_MANUAL_PENDING.

## Proposta verificável

O workflow .github/workflows/jaam-ai-real-granite-smoke.yml tenta executar um modelo GGUF real usando uma cópia compilada do llama.cpp em runner Linux/CPU efêmero do GitHub Actions. Diferentemente dos testes unitários anteriores, a intenção é baixar o GGUF oficial e produzir uma saída verdadeira do modelo, depois conferir logs e hashes antes de declarar sucesso.

**Isso NÃO equivale a validação científica, avaliação de qualidade ou medição do sistema integral de 8 GB.** Se a CI falhar ou expirar, a execução real continuará não comprovada.

## Versões fixadas

- Runtime: https://github.com/ggml-org/llama.cpp, tag v1.1.0, commit 171527522610996f5f0acf12334e185156ca8f44.
- GGUF: https://huggingface.co/ibm-granite/granite-4.0-1b-GGUF, Granite 4.0 1B Q4_K_M; model card indica Apache-2.0.
- Revisão de upload GGUF: 9d50b2b8f00cac46357c4f4823851987745f9dfe.
- Arquivo: granite-4.0-1b-Q4_K_M.gguf; tamanho: 1023645440 bytes.
- SHA-256 oficial do GGUF: 22ec0f9cc99a90185312de3c882c84e7bd6789bdd050389844380a01a831d7f1.

O clone verifica o commit do runtime, e o download do modelo só passa se os hashes e tamanho corresponderem aos valores anteriores. Não baixar via scripts remotos de instalação.

## Processo

1. Registrar a proveniência e os bloqueios. Construir llama-server do código-fonte fixado, com CPU genérica, sem backend GPU.
2. Baixar o GGUF do repositório IBM na revisão fixada e verificar integridade antes do uso.
3. Rodar local_llama_lab.py, com permissões restritas e flag --execute, durante uma sessão efêmera. O servidor fica em 127.0.0.1, 1 slot, 2 threads, contexto 2048, sem ferramentas, estado JaamSim, RCL, RAG, escrita CFG ou instalação da versão operacional.
4. Executar apenas um prompt fixo e curto, com no máximo 48 tokens. Coletar latência, hash da resposta, identificação do processo e amostras de memória.
5. Publicar review_summary.json e proveniência textual compacta; não carregar o arquivo de 1 GB ou logs brutos como artefatos do GitHub.

## Critérios de leitura

O status REAL_LOCAL_API_RESPONSE_ON_PINNED_PROCESS_REVIEW_REQUIRED, caso seja efetivamente obtido no CI, sustentará somente que o modelo real retornou uma resposta via runtime compilado e identificado, no ambiente CI. Não significa eficácia em tarefas industriais, ciência C1–C4 ou homologação de software.

A RAM medida por local_llama_lab.py não cobre a execução simultânea da JVM/JaamSim e do SO de um computador de 8 GB; esse gate permanece pendente. O workflow também não faz testes interativos da GUI Windows nem altera o launcher CMD.

## Próximos marcos

1. Conferir o resultado desta CI e os artefatos reais, incluindo eventuais falhas.
2. Repetir em PC de laboratório com hardware registrado.
3. Testar o modelo real com o envelope documental sintético da ponte C2 v0.12; depois corpus oficial curado, G0/G2 e adjudicação humana antes dos braços comparativos.
