# REHYDRATION — IA-Research-Orbitas-Complexidade-Provas

## Único comando de reprodução

```powershell
# 1. Clonar o repositório (já criado em GitHub):
git clone https://github.com/ebiossanto/IA-Research-Orbitas-Complexidade-Provis.git

# 2. Entrar no diretório
cd IA-Research-Orbitas-Complexidade-Provis

# 3. Instalar dependências Python
python -m pip install --upgrade pip
python -m pip install sympy scipy numpy z3-solver

# 3. (Opcional) Verificar glucose nativo
# O glucose deve estar em C:\Lab\solvers\glucose\glucose_release.exe
# ou definir a variável de ambiente GODEL_GLUCOSE_EXE

# 4. Executar todos os experimentos (gerará resultados em experiments/results/)
python experiments\run_experimentos.py --todos --ns 4,5 --dmax 3

# 5. Rodar testespytest (todos determinísticos, semente 20261015)
python -m pytest tests -v

# 6. Verificar artefatos (índice SHA-256)
type traceability\MATH_CODE_MAP.md
```

## Estrutura de artefatos esperada

Após o passo 4, a pasta `experiments/results/` conterá:

- `e1_inventario.json` — Inventário dinâmico (15 instâncias)
- `e2_sintese.json` — Síntese exata de Lyapunov
- `e3_escalonamento.json` — Curvas de escalonamento
- `e4_verificar_vs_buscar.json` — Custo de verificar vs buscar
- `e5_ponte_H1.json` — Ponte Lyapunov ⇒ prova (H1)

### Índice de artefatos

```powershell
# Verificar integridade dos arquivos
.\scripts\verificar_integridade.ps1
```

ou, manualmente:

```powershell
Get-ChildItem experiments\results -Recurse | ForEach-Object {
    $sha = (Get-FileHash $_.FullName -Algorithm SHA256).Hash
    Write-Host "$($_.Name): $sha"
}
```

## Scripts úteis

### verificar_integridade.ps1 (PowerShell)

```powershell
Get-ChildItem experiments\results -Recurse -File | ForEach-Object {
    $sha = (Get-FileHash $_.FullName -Algorithm SHA256).Hash
    Write-Host "$($_.Name): $sha"
}
```

### reproducir.py (Python, alternativa)

```python
import json, hashlib, sys
from pathlib import Path

results_dir = Path("experiments/results")
for p in sorted(results_dir.glob("*.json")):
    data = json.loads(p.read_text())
    seed = data.get("seed", "?")
    experiment = data.get("experimento", "?")
    # Recalcular SHA-256
    computed = hashlib.sha256(p.read_bytes()).hexdigest()
    stored = data.get("resultados", {}).get("index", {}).get("sha256", "?")
    status = "OK" if computed == stored else "MISMATCH"
    print(f"{p.name}: {status} (semente={seed}, experimento={experiment})")
```

## Desenvolvimento

Para adicionar novos experimentos:

1. Editar `experiments/run_experimentos.py` com o novo experimento.
2. Garantir que a semente `SEED = 20261015` seja usada onde relevante.
3. Adicionar entrada no `indice_artefatos.json` após a execução.
4. Atualizar `traceability/MATH_CODE_MAP.md` com o novo mapeamento código ↔ teste ↔ arquivo.

## Connection to the broader work

This repository (Eixo B) is the second of two independent repos that together form the research program on Gödel-connections to dynamical systems, following the Ten-Proofs methodology with 5-level certification. The first repo (Eixo A: Lyapunov × aritmética limitada) is at `IA-Research-Lyapunov-Aritmetica-Limitada`. Together they demonstrate:

- **Eixo A**: Certificados de Lyapunov de grau d são verificáveis em tempo polinomial, com cota combinatória para o template (2ⁿ monômios).
- **Eixo B**: A ausência de órbitas periódicas pode ser refutada via SAT/DRAT; o tamanho da prova DRAT cresce linearmente em N (o período), e a correlação com o grau do certificado de Lyapunov mostra evidência empírica (não prova) de H1.

## Certificação Ten-Proofs

- Níveis 0-3: verificados internamente (20/20).
- Nível 4: auditoria externa pendente — revisar `formal-certification/docs/certificado_externo.md`.
- Espectro de confiança: δ 0,92 ≥ γ 0,90 ≥ β 0,80 ≥ ρ 0,78 (ordem satisfeita).