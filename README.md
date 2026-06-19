<div align="center">

<h1>🏥 HealthLink</h1>

<p><strong>Sistema inteligente de recomendação e localização hospitalar</strong></p>

<p>
  <img src="https://img.shields.io/badge/versão-0.1.0--alpha-blue?style=flat-square" alt="Versão"/>
  <img src="https://img.shields.io/badge/status-em%20desenvolvimento-yellow?style=flat-square" alt="Status"/>
  <img src="https://img.shields.io/badge/licença-GPL--3.0-green?style=flat-square" alt="Licença"/>
  <img src="https://img.shields.io/badge/C%2B%2B-17-blue?style=flat-square&logo=cplusplus&logoColor=white" alt="C++17"/>
  <img src="https://img.shields.io/badge/C-99-blue?style=flat-square&logo=c&logoColor=white" alt="C99"/>
  <img src="https://img.shields.io/badge/WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white" alt="WebAssembly"/>
  <img src="https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"/>
</p>

<p>
  <img src="https://img.shields.io/badge/Crow%20Framework-C%2B%2B%20HTTP-8B5CF6?style=flat-square" alt="Crow"/>
  <img src="https://img.shields.io/badge/Emscripten-WASM%20Compiler-6366F1?style=flat-square" alt="Emscripten"/>
  <img src="https://img.shields.io/badge/Leaflet.js-Mapas-199900?style=flat-square&logo=leaflet&logoColor=white" alt="Leaflet"/>
</p>

</div>

---

## 📋 Sumário

- [Sobre o projeto](#-sobre-o-projeto)
- [Arquitetura](#-arquitetura)
- [Stack tecnológica](#-stack-tecnológica)
- [Estrutura do repositório](#-estrutura-do-repositório)
- [Pré-requisitos](#-pré-requisitos)
- [Instalação e configuração](#-instalação-e-configuração)
- [Compilando o módulo WebAssembly](#-compilando-o-módulo-webassembly)
- [Rodando o backend](#-rodando-o-backend)
- [Banco de dados](#-banco-de-dados)
- [API REST](#-api-rest)
- [Algoritmo de recomendação](#-algoritmo-de-recomendação)
- [Roadmap](#-roadmap)
- [Equipe](#-equipe)
- [Licença](#-licença)

---

## 💡 Sobre o projeto

O **HealthLink** resolve um problema real: encontrar rapidamente o hospital certo para a sua necessidade. Diferente de apps de mapa convencionais que apenas exibem os hospitais mais próximos, o HealthLink recomenda as unidades mais **adequadas** para cada usuário, levando em conta:

- 📍 Localização geográfica atual
- 🩺 Especialidade médica necessária
- 💳 Convênio do usuário

O algoritmo de recomendação é implementado em **C++ e compilado para WebAssembly**, rodando diretamente no browser do usuário — sem latência extra de servidor, com performance nativa.

---

## 🏗 Arquitetura

O projeto segue o padrão **MVC** adaptado para a stack C++/WASM:

```
┌─────────────────────────────────────────────────────┐
│                  VIEW (Browser)                     │
│                                                     │
│  HTML + CSS          JavaScript (UI)                │
│  Estrutura visual    DOM · eventos · Leaflet.js     │
│                           ↕ chama                   │
│                      WebAssembly (.wasm)            │
│                      Scoring em C++ — roda local    │
└────────────────────┬────────────────────────────────┘
                     │ fetch() / JSON (REST API)
┌────────────────────▼────────────────────────────────┐
│             CONTROLLER (Servidor C++)               │
│                                                     │
│  Crow Framework — HTTP server                       │
│  Rotas · autenticação JWT · validações              │
└────────────────────┬────────────────────────────────┘
                     │ SQL queries
┌────────────────────▼────────────────────────────────┐
│                MODEL (MySQL 8)                      │
│                                                     │
│  Usuario · PerfilSaude · Hospital                   │
│  Convenio · Especialidade · tabelas de junção       │
└─────────────────────────────────────────────────────┘
```

> **Por que WASM no frontend?**
> O WebAssembly não substitui o JavaScript — ele o complementa. O JS continua sendo o "host" responsável pelo DOM, eventos e chamadas de API. O módulo `.wasm` recebe a lista de hospitais do JS, aplica os pesos do algoritmo e devolve o ranking ordenado. Isso elimina uma ida e volta ao servidor no momento mais crítico do app.

---

## 🛠 Stack tecnológica

| Camada | Tecnologia | Uso |
|--------|-----------|-----|
| Frontend — UI | HTML5 + CSS3 + JavaScript ES2022 | Interface, DOM, eventos |
| Frontend — Mapas | Leaflet.js | Mapa interativo |
| Frontend — Scoring | C++ → Emscripten → `.wasm` | Algoritmo de recomendação |
| Backend | C++17 + Crow Framework | Servidor HTTP / API REST |
| Banco de dados | MySQL 8.0 | Persistência |
| Build WASM | Emscripten (emcc) | Compilação C++ → WebAssembly |
| Versionamento | Git + GitHub | Controle de versão |

---

## 📁 Estrutura do repositório

```
Healthy-Link/
│
├── backend/                    # Servidor C++ (Crow)
│   ├── src/
│   │   ├── main.cpp            # Entrada do servidor
│   │   ├── routes/
│   │   │   ├── auth.cpp        # POST /api/auth/login, /register
│   │   │   ├── hospitals.cpp   # GET  /api/hospitals, /hospitals/:id
│   │   │   └── user.cpp        # GET/PUT /api/user/profile
│   │   ├── models/
│   │   │   ├── user.cpp        # Model: Usuario + PerfilSaude
│   │   │   └── hospital.cpp    # Model: Hospital + relações
│   │   └── middleware/
│   │       └── auth.cpp        # Validação JWT
│   ├── include/
│   │   └── crow/               # Crow Framework (header-only)
│   └── CMakeLists.txt
│
├── wasm/                       # Módulo WebAssembly (C++)
│   ├── src/
│   │   └── scoring.cpp         # Algoritmo de recomendação
│   ├── include/
│   │   └── scoring.h
│   └── build.sh                # Script de compilação Emscripten
│
├── frontend/                   # Interface (HTML/CSS/JS)
│   ├── index.html              # Tela inicial / login
│   ├── map.html                # Mapa inteligente
│   ├── profile.html            # Perfil de saúde
│   ├── hospital.html           # Detalhes do hospital
│   ├── css/
│   │   ├── style.css           # Estilos globais
│   │   └── components.css      # Componentes reutilizáveis
│   ├── js/
│   │   ├── app.js              # Inicialização
│   │   ├── api.js              # Chamadas fetch() à API
│   │   ├── map.js              # Integração Leaflet
│   │   └── scoring-bridge.js   # Carrega e chama o módulo .wasm
│   └── wasm/
│       ├── scoring.wasm        # Módulo compilado (gerado pelo build.sh)
│       └── scoring.js          # Glue code gerado pelo Emscripten
│
├── database/
│   ├── schema.sql              # Criação das tabelas
│   └── seed.sql                # Dados iniciais para teste
│
├── docs/
│   └── MVP_HealthLink_1.0.docx # Documento de especificação do MVP
│
├── .gitignore
├── LICENSE                     # GPL-3.0
└── README.md
```

---

## ✅ Pré-requisitos

Antes de começar, certifique-se de ter instalado:

- **g++ 11+** ou **clang++ 13+** com suporte a C++17
- **CMake 3.20+**
- **Emscripten SDK (emsdk)** — para compilar o módulo WASM
- **MySQL 8.0+**
- **vcpkg** — para gerenciar dependências C++ (Crow, nlohmann/json)
- **Node.js 18+** (opcional) — para servidor de desenvolvimento do frontend

### Instalando o Emscripten

```bash
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
./emsdk install latest
./emsdk activate latest
source ./emsdk_env.sh   # Linux/macOS
# ou: emsdk_env.bat     # Windows
```

### Instalando o Crow via vcpkg

```bash
git clone https://github.com/microsoft/vcpkg.git
cd vcpkg && ./bootstrap-vcpkg.sh
./vcpkg install crow
./vcpkg install nlohmann-json
```

---

## 🚀 Instalação e configuração

```bash
# 1. Clone o repositório
git clone https://github.com/brzRaven01001/Healthy-Link.git
cd Healthy-Link

# 2. Configure as variáveis de ambiente
cp .env.example .env
# Edite o .env com suas credenciais MySQL e chave JWT
```

**Exemplo de `.env`:**

```env
DB_HOST=localhost
DB_PORT=3306
DB_NAME=healthlink
DB_USER=root
DB_PASSWORD=sua_senha

JWT_SECRET=sua_chave_secreta_aqui
SERVER_PORT=8080
```

---

## 🔧 Compilando o módulo WebAssembly

O módulo WASM contém o algoritmo de scoring em C++. Compile com:

```bash
cd wasm
chmod +x build.sh
./build.sh
```

O script `build.sh` executa:

```bash
emcc src/scoring.cpp \
  -O3 \
  -o ../frontend/wasm/scoring.js \
  -s WASM=1 \
  -s EXPORTED_FUNCTIONS='["_scoreHospitals", "_freeMemory"]' \
  -s EXPORTED_RUNTIME_METHODS='["ccall", "cwrap"]' \
  -s ALLOW_MEMORY_GROWTH=1
```

> O Emscripten gera dois arquivos: `scoring.wasm` (o binário) e `scoring.js` (glue code que o browser usa para carregar o módulo).

---

## ▶️ Rodando o backend

```bash
cd backend

# Compile o servidor
cmake -B build -DCMAKE_TOOLCHAIN_FILE=/path/to/vcpkg/scripts/buildsystems/vcpkg.cmake
cmake --build build

# Execute
./build/healthlink-server
# Servidor rodando em http://localhost:8080
```

### Frontend (desenvolvimento)

```bash
cd frontend
# Qualquer servidor HTTP estático funciona, por exemplo:
npx serve .
# ou: python3 -m http.server 3000
```

Acesse `http://localhost:3000`

---

## 🗄 Banco de dados

### Criando o schema

```bash
mysql -u root -p < database/schema.sql
mysql -u root -p healthlink < database/seed.sql
```

### Modelo de dados

```
Usuario          PerfilSaude       Hospital
─────────        ────────────      ────────────────────
id (PK)          id (PK)           id (PK)
nome             usuario_id (FK)   nome
email            especialidade_id  endereco
senha_hash                         telefone
idade                              latitude
sexo                               longitude

UsuarioConvenio       HospitalConvenio       HospitalEspecialidade
───────────────       ────────────────       ─────────────────────
usuario_id (FK)       hospital_id (FK)       hospital_id (FK)
convenio_id (FK)      convenio_id (FK)       especialidade_id (FK)
```

> **Nota:** a tabela `Consulta` foi intencionalmente excluída do MVP 1.0 e será implementada na v2.0.

---

## 🌐 API REST

Base URL: `http://localhost:8080/api`

Endpoints protegidos exigem header: `Authorization: Bearer <token>`

### Autenticação

| Método | Endpoint | Auth | Descrição |
|--------|----------|------|-----------|
| `POST` | `/auth/register` | — | Cadastro de novo usuário |
| `POST` | `/auth/login` | — | Login — retorna JWT |

### Usuário

| Método | Endpoint | Auth | Descrição |
|--------|----------|------|-----------|
| `GET` | `/user/profile` | ✅ | Retorna perfil do usuário logado |
| `PUT` | `/user/profile` | ✅ | Atualiza perfil de saúde |
| `GET` | `/convenios` | — | Lista todos os convênios |
| `GET` | `/especialidades` | — | Lista todas as especialidades |

### Hospitais

| Método | Endpoint | Auth | Descrição |
|--------|----------|------|-----------|
| `GET` | `/hospitals` | ✅ | Lista hospitais (aceita `?lat=&lng=&especialidade=&convenio=`) |
| `GET` | `/hospitals/:id` | ✅ | Detalhes de um hospital |

> O ranking dos hospitais **não é feito pelo backend**. O endpoint `/hospitals` retorna os dados brutos e o módulo `.wasm` aplica os pesos localmente no browser.

---

## 🧮 Algoritmo de recomendação

O núcleo do HealthLink. Implementado em `wasm/src/scoring.cpp` e compilado para WebAssembly.

### Pesos do score

| Critério | Peso | Cálculo |
|----------|------|---------|
| Distância | 40% | Haversine entre usuário e hospital (km) |
| Especialidade | 35% | 1.0 se compatível, 0.0 se não |
| Convênio | 25% | 1.0 se aceito, 0.0 se não |

### Score final

```
score = (1 - distância_normalizada) × 0.40
      + especialidade_match         × 0.35
      + convenio_match              × 0.25
```

Quanto maior o score, mais adequado o hospital para o usuário.

### Chamando o módulo no JavaScript

```javascript
// scoring-bridge.js
const scoringModule = await loadScoringModule(); // carrega o .wasm
const scoreHospitals = scoringModule.cwrap('scoreHospitals', 'number', ['string', 'string']);

const ranked = scoreHospitals(
  JSON.stringify(hospitalsArray),
  JSON.stringify(userProfile)
);
```

---

## 🗺 Roadmap

- [x] **v0.1** — Especificação do MVP, modelagem de dados, definição de arquitetura
- [ ] **v1.0** — Cadastro, login, perfil de saúde, geolocalização, mapa, algoritmo WASM, detalhes do hospital
- [ ] **v2.0** — Rotas até o hospital, favoritos, avaliações, histórico de consultas
- [ ] **v3.0** — Portal administrativo, cadastro de hospitais e convênios
- [ ] **v4.0** — Gestão hospitalar, controle de atendimento, dashboard operacional
- [ ] **v5.0** — Inteligência Artificial, previsão de demanda, integração com sistemas hospitalares

---

## 👥 Equipe

| Nome | Papel | Responsabilidades |
|------|-------|------------------|
| Alan Araújo, Matheus Barros, Murilo Leone | Arquiteto / Full Stack | Modelagem, algoritmo WASM (C++/Emscripten), integração geral, documentação |
| Matheus Barros | Frontend Developer | Interface, CSS, integração Leaflet, JavaScript |
| Murilo Leone  | Backend Developer | API Crow, banco MySQL, autenticação JWT |

---

## 📄 Licença

Este projeto é licenciado sob a **GNU General Public License v3.0**.

Isso significa que você pode usar, estudar, modificar e distribuir este software livremente, desde que qualquer trabalho derivado seja também distribuído sob a mesma licença GPL-3.0.

```
Copyright (C) 2026  Matheus Barros Ferreira e colaboradores

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
GNU General Public License for more details.
```

Veja o arquivo [LICENSE](LICENSE) para o texto completo, ou acesse [gnu.org/licenses/gpl-3.0](https://www.gnu.org/licenses/gpl-3.0.html).

---

<div align="center">
  <sub>Feito com ❤️ pela Equipe Health Link — 2026</sub>
</div>