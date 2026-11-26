# 📋 Pendências e Próximos Passos — PhyloResistance AI

> Rastreabilidade técnica da plataforma de Inteligência Artificial para Predição de Resistência Antimicrobiana (AMR) e Mapeamento Genômico via XAI.

---

## ✅ 1. O que já está Concluído e Validado

- **Rigor Científico & Anti-Vazamento Clonal (REG-01 a REG-15):**
  - **Particionamento Filogenético (REG-01/09):** Divisão de dados em clusters de distância evolutiva MinHash-Mash ($\ge 0.015$), garantindo separação estrita de clones pandêmicos (*E. coli* ST131).
  - **Desduplicação Genômica (REG-02):** Remoção de isolados quase-idênticos (Mash $\le 0.0005$) pré-divisão.
  - **Engenharia de Atributos In-Fold (REG-03):** Seleção de $k$-mers e unitigs ($k=31$) estritamente dentro da dobra de treino, sem vazamento de dados futuros.
  - **Métricas Clínicas Formais (REG-04/05):** Avaliação por AUPRC, AUROC, VME (*Very Major Error* / falso sensível), ME e intervalos de confiança via bootstrap estratificado por bloco filogenético (IC 95%).
  - **Curadoria e QC de Genomas (REG-06/07):** Harmonização fenotípica EUCAST/CLSI com recálculo padronizado de MIC e funil de exclusão de genomas fragmentados (tamanho, contigs, N50).
  - **Explicabilidade Mecanística Físico-Genômica (REG-10):** Agregação de valores TreeSHAP mapeados diretamente nas coordenadas de anotação de referência GFF3 (`NC_000913.3`), com testes de ablação e estabilidade Spearman.
  - **Predição Conformal & Calibração (REG-11):** Calibração de probabilidade (ECE) e abstenção clínica controlada (`indeterminado`) em isolados de alta incerteza.
- **Escada Rigorosa de Modelos (B0 a B6):**
  - B0 (Frequência Majoritária), B1 (Regras Mecanísticas CARD), B2 (Regressão Logística L1), B3 (Gradient Boosting XGBoost/LightGBM), B4 (Ensemble Consciente de Filogenia), B5 (Linear Esparso Unitigs) e B6 (Convolucional 1D sobre sequências).
- **Extensões Clínicas & Multi-Espécie (Fases 6 e 7):**
  - Suporte a genomas em formato FASTQ com pipeline integrado de trimagem e montagem.
  - Regressão quantitativa contínua de $\log_2(\text{MIC})$ aderente à norma ISO 20776-2 (concordância essencial $\pm 1$ diluição e categórica).
  - Expansão multi-espécie para *Klebsiella pneumoniae* (ceftriaxona/gentamicina) e *Staphylococcus aureus* (oxacilina / MRSA / *mecA*).
  - Validação externa independente sobre a coorte NCBI Pathogen Detection AST.
- **API REST em FastAPI & CLI (`phyloresistance`):**
  - Endpoints `/v1/predicoes`, `/v1/modelos`, `/health` e `/ready` com validação de arquivos FASTA/FASTQ, rate limiting e autenticação por API Key.
  - CLI com comando de demonstração ponta a ponta (`phyloresistance demo`).
- **Qualidade & CI:**
  - Suíte completa de **27 testes automatizados** passando no `pytest`.
  - Linter `ruff` 100% limpo sem violações de importação ou regras de código.

---

## 🚀 2. Melhorias Futuras (Backlog de Engenharia)

- [ ] **Worker Assíncrono Distribuído em Nuvem (Celery / Redis / SQS):**
  - Implementar pool de workers dedicados para execução paralela de montagens genômicas pesadas de FASTQ em lotes hospitalares.
- [ ] **Conexão Direta ao Repositório BV-BRC via API:**
  - Integrar cliente de sincronização automática com a API pública do BV-BRC para atualização periódica de novos genomas com AST anotado.
- [ ] **Interface Web / Dashboard Clínico em React:**
  - Desenvolver frontend para visualização de relatórios genômicos, curvas de calibração conformal e mapa circular de loci AMR para uso por microbiologistas.

---

## 🛠️ 3. Dependências Externas (Infraestrutura / Terceiros)

- [ ] **Servidor Redis / RabbitMQ:**
  - Broker de mensagens para orquestração da fila de predições genômicas assíncronas (`REDIS_URL`).
- [ ] **Ambiente de Execução em Nuvem com GPU (Opcional para Treinamento B6):**
  - Instâncias com aceleração CUDA para re-treinamento periódico de modelos de sequência convolucionais profundos (B6) em genomas bacterianos completos.
- [ ] **Chaves de API para Produção (`PHYLORESISTANCE_API_KEY`):**
  - Configurar chave corporativa para autenticação no header HTTP de produção.
