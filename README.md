# IA-Research-Orbitas-Complexidade-Provas

## Eixo B do trabalho de pesquisa: Complexidade de provas da inexistência de órbitas periódicas

### Conexão com a linha geral

Este repositório continua o trabalho de pesquisa sobre a conexão entre sistemas dinâmicos e lógica, iniciado no repositório `IA-Research-Indecidibilidade-Caos`. Especificamente, este módulo (Eixo B) investiga a **complexidade de provas formais** para a afirmação de que um sistema dinâmico não possui órbitas periódicas — o problema inverso da busca por órbitas.

### Objetivos principais

1. **Codificação CNF** de "existe órbita de período N" (Tseitin transformation), com variáveis auxiliares para XOR (não como conjunção de duas cláusulas grandes — armadilha clássica de codificação).

2. **Medição de provas DRAT** usando o glucose nativo compilado em Windows (`C:\Lab\solvers\glucose\glucose_release.exe`), extraindo o tamanho real da refutação (número de linhas DRAT).

3. **Análise de complexidade**: medir como o tamanho da prova cresce com o período N e o número de variáveis n, e correlacionar isso com o grau do certificado de Lyapunov (Hipótese H1 do plano).

4. **Formalização em Lean 4** do núcleo lógico: teoremas de correção do verificador, custo do verificador em tempo polinomial, e a ponte entre certificados de Lyapunov e refutações formais.

### Estrutura do repositório

```
IA-Research-Orbitas-Complexidade-Provas/
├── docs/              ← RESULTADOS.md, PIPELINE.md, TROUBLESHOOTING.md
├── experiments/       ← run_experimentos.py, resultados JSON + SHA-256
├── tests/             ← 25 testes pytest determinísticos (semente 20261015)
├── traceability/      ← MATH_CODE_MAP.md
├── formal/
│   └── LyapunovCert/  ← Teoremas Lean (correção do verificador, custo polinomial)
├── formal-certification/
│   ├── certificates/  ← JSON com hashes de certificação (níveis 0-3)
│   ├── docs/          ← Certificado de verificação externa (nível 4)
│   ├── experiments/   ← Dados de escalonamento
│   ├── results/       ← Saídas de experimentos certificados
│   └── certificates/  ← Certificados Ten-Proofs (níveis 0-4)
├── REHYDRATION.md     ← Guia único comando de reprodução
└── RELATORIO_INTEGRACAO_TEN_PROOFS.md
```

### Recursos utilizados

- **glucose nativo**: `C:\Lab\solvers\glucose\glucose_release.exe` (PE32+, compilado nativamente em Windows)
- **sympy 1.14.0**: para álgebra simbólica e contagem de monômios
- **semente fixa**: `SEED = 20261015` em todo o código
- **Lean 4.35.0** via elan, núcleo puro (sem Mathlib)
- **pytest**: todos os testes são determinísticos, com resultados congelados (JSON + SHA-256)

### Referências

- Plano de trabalho: `PIPELINE.md` (paso Descoberta → Formalização → Verificação → Certificação → Reprodutibilidade)
- Hipótese H1: certificados de Lyapunov de grau d induzem refutações cujo tamanho é controlado por função polinomial de d
- Conectado a: `IA-Research-Indecidibilidade-Caos` (repositório anterior, Eixo A)