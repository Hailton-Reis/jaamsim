# JAAM-AI v0.14 — primeira inferência Granite real com documentos C2 sintéticos

**Estado:** candidato de engenharia; G0/G2 pendentes; P004 DENY; Full45 NO-GO; aceite gráfico Windows pendente.

## Hipótese operacional testada

A v0.13 já executou uma inferência real do IBM Granite 4.0 1B GGUF Q4_K_M no llama.cpp em Linux/CPU. A v0.14 mantém a mesma origem de pesos, revisão, hash SHA-256, commit de runtime e isolamento, mas adiciona uma segunda sessão com documentos C2 **sintéticos**. Não faz benchmark C1–C4 e não substitui a versão do JaamSim no Drive.

## Protocolo

O workflow `.github/workflows/jaam-ai-real-granite-smoke.yml` executa no mesmo runner e utiliza arquivos previamente conferidos:
- llama.cpp tag v1.1.0, commit `171527522610996f5f0acf12334e185156ca8f44`.
- GGUF IBM Granite 4.0 1B Q4_K_M, 1.023.645.440 bytes e SHA-256 `22ec0f9cc99a90185312de3c882c84e7bd6789bdd050389844380a01a831d7f1`.
- Corpus de laboratório `extensions/academic-assistant/examples/c2-preflight` com manifesto e conteúdo validados por SHA-256.

A execução cria uma segunda instância local `llama-server`, em `127.0.0.1:9932`, CPU e sem GPU, um slot, duas threads e contexto de 4096 tokens. O cliente não recebe ferramentas de estado, permissões de escrita, CFG ou acesso ao chat principal.

Há dois cenários:
1. **Sem evidência:** pergunta sem sobreposição documental; a ponte C2 deve abster-se sem qualquer GET/POST ao modelo.
2. **Com evidência:** pergunta sintética sobre Queue/Server; documento e citação recuperados alimentam um único POST no Granite real. O programa verifica o envelope, os hashes, as permissões e a estrutura da resposta.

## Critérios de observação

A CI somente passa se a segunda consulta retornar um texto não vazio com modelo real, hash pinado e nenhuma ferramenta de estado. A resposta textual e os logs brutos **não são publicados** nos artefatos. A evidência compacta registra hashes, citações disponíveis, citações efetivamente mencionadas, referências fora do corpus, número de chamadas, tempo e memória amostrada.

**A presença de citação não comprova que ela fundamenta a resposta.** O resumo da CI tem o campo `citations_validated_as_answer_support=false`, sem métricas de acurácia ou efeito experimental. Se o texto não citar nenhuma fonte, deve ser reportado como tal, não apresentado como resposta fundamentada.

## Limites ainda não resolvidos

- Não demonstra execução no computador pessoal ou no Windows gráfico.
- A medição de RAM é do processo servidor e do runner; não mede JaamSim+JVM+RAG+modelo em uma máquina de 8 GB.
- O corpus é artificial, não a documentação oficial versionada; direitos, cobertura e validade de fontes reais precisam de curadoria e revisão.
- Não há adjudicação das 54 tarefas nem autorização G0/G2; nenhuma alegação científica confirmatória.
- Nenhuma alteração automática em modelos, runtime operacional, CMD, Google Drive ou PRs anteriores.

**Próximo objetivo após a CI:** revisar a qualidade das respostas reais separadamente, introduzir critérios de sustentação de citações e iniciar testes de conjunto documental de desenvolvimento, sem usar dados cegos ou antecipar inferência científica.
