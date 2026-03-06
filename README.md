# Roteador Vetor de Distância — Grupo 6

Implementação do protocolo de roteamento **Vetor de Distância (Distance Vector)** com algoritmo de Bellman-Ford, sumarização de rotas e Split Horizon.

Disciplina: Redes de Computadores — UFCG  

---

## Funcionalidades

- Algoritmo de Bellman-Ford via `POST /receive_update`
- Sumarização de rotas adjacentes (sem bibliotecas externas)
- Split Horizon opcional (`--split-horizon`)
- Endpoint `GET /routes` para inspeção da tabela de roteamento
- Leitura de topologia via arquivos `.csv`
- Envios periódicos configuráveis

---

## Instalação

```bash
pip install flask requests
```

---

## Como executar

```bash
python roteador.py -p <porta> -f <arquivo.csv> --network <rede/prefixo> [--address <ip>] [--interval <segundos>] [--split-horizon]
```

### Parâmetros

| Parâmetro | Obrigatório | Descrição |
|---|---|---|
| `-p` / `--port` | Sim | Porta do servidor Flask |
| `-f` / `--file` | Sim | Arquivo CSV com vizinhos |
| `--network` | Sim | Rede administrada (ex: `10.1.0.0/24`) |
| `--address` | Não | IP real da máquina (obrigatório no lab com múltiplas máquinas) |
| `--interval` | Não | Intervalo entre atualizações em segundos (padrão: 10) |
| `--split-horizon` | Não | Ativa Split Horizon |

---

## Exemplo local (topologia triangular)

Abra 3 terminais:

```bash
# Terminal 1 — Roteador A
python roteador.py -p 5000 -f exemplo/config_A.csv --network 10.0.0.0/24

# Terminal 2 — Roteador B
python roteador.py -p 5001 -f exemplo/config_B.csv --network 10.0.1.0/24

# Terminal 3 — Roteador C
python roteador.py -p 5002 -f exemplo/config_C.csv --network 10.0.2.0/24
```

Verifique a tabela de roteamento:

```bash
curl http://127.0.0.1:5000/routes
```

Após convergência, a rota de A para C deve ter custo **3** (via B), e não 10 (direto).

---

## Exemplo com IPs reais (laboratório)

```bash
python roteador.py -p 5000 -f exemplo/config_A.csv --network 10.0.0.0/24 --address 192.168.10.23
```

---

## Formato do CSV de vizinhos

```csv
neighbor_address,cost
192.168.0.2:5000,1
192.168.0.7:5000,2
```

Também aceita o formato alternativo:

```csv
vizinho,custo
127.0.0.1:5001,1
127.0.0.1:5002,10
```

---

## Formato da mensagem (`POST /receive_update`)

```json
{
  "sender_address": "192.168.0.1:5000",
  "routing_table": {
    "10.1.0.0/24": { "cost": 0, "next_hop": "10.1.0.0/24" },
    "10.2.0.0/24": { "cost": 1, "next_hop": "192.168.0.2:5000" }
  }
}
```

---

## Estrutura do projeto

```
├── roteador.py       # Implementação principal do protocolo
├── requirements.txt
└── exemplo/
    ├── config_A.csv
    ├── config_B.csv
    ├── config_C.csv
    └── topologia.json
```
