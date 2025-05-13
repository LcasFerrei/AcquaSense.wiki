<html>
<body>
<!--StartFragment--><html><head></head><body><p>Claro! Aqui está um exemplo de estrutura de <strong>wiki para o projeto AcquaSense</strong>, que pode ser usado em plataformas como GitHub, Notion, Confluence ou similares:</p>
<hr>
<h1>🌊 Welcome to the AcquaSense Wiki!</h1>
<h2>📘 Visão Geral</h2>
<p><strong>AcquaSense</strong> é uma solução inteligente de monitoramento de consumo de água baseada em IoT, projetada para promover o uso consciente e sustentável desse recurso. Com sensores conectados via protocolo MQTT, um back-end robusto em Django e uma interface amigável em React, a plataforma oferece visualização em tempo real, histórico de uso e alertas para vazamentos ou picos de consumo.</p>
<hr>
<h2>🔧 Arquitetura do Sistema</h2>
<p><strong>Componentes principais:</strong></p>
<ul>
<li>
<p><strong>Sensor IoT (ESP32):</strong> coleta dados de consumo hídrico.</p>
</li>
<li>
<p><strong>Broker MQTT (HiveMQ):</strong> realiza a comunicação entre os sensores e o back-end.</p>
</li>
<li>
<p><strong>Back-end (Django):</strong> armazena e processa os dados recebidos.</p>
</li>
<li>
<p><strong>Front-end (React):</strong> exibe os dados de forma interativa para o usuário final.</p>
</li>
</ul>
<p><strong>Tópico MQTT:</strong> <code inline="">teste/acquasense</code><br>
<strong>Porta:</strong> 8884 (TLS/SSL habilitado)</p>
<hr>
<h2>✅ Requisitos</h2>
<h3>Requisitos Funcionais:</h3>
<ul>
<li>
<p>Coletar dados de consumo em tempo real.</p>
</li>
<li>
<p>Exibir dados históricos por período.</p>
</li>
<li>
<p>Enviar alertas em caso de consumo anômalo.</p>
</li>
<li>
<p>Cadastro e autenticação de usuários.</p>
</li>
</ul>
<h3>Requisitos Não Funcionais:</h3>
<ul>
<li>
<p>Alta disponibilidade do sistema.</p>
</li>
<li>
<p>Interface responsiva e acessível.</p>
</li>
<li>
<p>Conectividade segura entre dispositivos.</p>
</li>
</ul>
<hr>
<h2>🧪 Plano de Testes</h2>
<ul>
<li>
<p><strong>Testes de Integração:</strong></p>
<ul>
<li>
<p>Comunicação ESP32 &lt;-&gt; MQTT.</p>
</li>
<li>
<p>MQTT &lt;-&gt; Back-end (via Django).</p>
</li>
</ul>
</li>
<li>
<p><strong>Testes de Validação:</strong></p>
<ul>
<li>
<p>Armazenamento correto no banco de dados.</p>
</li>
<li>
<p>Exibição correta no front-end.</p>
</li>
</ul>
</li>
<li>
<p><strong>Testes de Interface:</strong></p>
<ul>
<li>
<p>Usabilidade e acessibilidade.</p>
</li>
<li>
<p>Layout responsivo em diferentes dispositivos.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>⚠️ Gestão de Riscos</h2>

Risco | Impacto | Mitigação
-- | -- | --
Falha na comunicação MQTT | Alto | Reconexão automática no ESP32
Internet instável do usuário | Médio | Buffer local de dados e envio posterior
Sobrecarga de requisições | Alto | Otimização do backend e escalabilidade horizontal


<hr>
<h2>🧑‍💻 Equipe</h2>
<ul>
<li>
<p><strong>Jardiana Galvão</strong> – Gerente de Projeto e Desenvolvedora</p>
</li>
<li>
<p>[Demais integrantes do grupo, se aplicável]</p>
</li>
</ul>
<hr>
<h2>🔗 Recursos</h2>
<ul>
<li>
<p><a href="https://github.com/">Repositório GitHub (se houver)</a></p>
</li>
<li>
<p><a href="https://mqtt.org/">Documentação do MQTT</a></p>
</li>
<li>
<p><a href="https://www.gov.br/governodigital/pt-br/vlibras">VLibras (se integrado ao projeto)</a></p>
</li>
</ul>
<hr>
<p>Se quiser, posso adaptar para um template markdown para GitHub ou estruturar isso para Notion com links internos. Deseja isso?</p></body></html><!--EndFragment-->
</body>
</html>Claro! Aqui está um exemplo de estrutura de **wiki para o projeto AcquaSense**, que pode ser usado em plataformas como GitHub, Notion, Confluence ou similares:

---

# 🌊 Welcome to the AcquaSense Wiki!

## 📘 Visão Geral

**AcquaSense** é uma solução inteligente de monitoramento de consumo de água baseada em IoT, projetada para promover o uso consciente e sustentável desse recurso. Com sensores conectados via protocolo MQTT, um back-end robusto em Django e uma interface amigável em React, a plataforma oferece visualização em tempo real, histórico de uso e alertas para vazamentos ou picos de consumo.

---

## 🔧 Arquitetura do Sistema

**Componentes principais:**

* **Sensor IoT (ESP32):** coleta dados de consumo hídrico.
* **Broker MQTT (HiveMQ):** realiza a comunicação entre os sensores e o back-end.
* **Back-end (Django):** armazena e processa os dados recebidos.
* **Front-end (React):** exibe os dados de forma interativa para o usuário final.

**Tópico MQTT:** `teste/acquasense`
**Porta:** 8884 (TLS/SSL habilitado)

---

## ✅ Requisitos

### Requisitos Funcionais:

* Coletar dados de consumo em tempo real.
* Exibir dados históricos por período.
* Enviar alertas em caso de consumo anômalo.
* Cadastro e autenticação de usuários.

### Requisitos Não Funcionais:

* Alta disponibilidade do sistema.
* Interface responsiva e acessível.
* Conectividade segura entre dispositivos.

---

## 🧪 Plano de Testes

* **Testes de Integração:**

  * Comunicação ESP32 <-> MQTT.
  * MQTT <-> Back-end (via Django).
* **Testes de Validação:**

  * Armazenamento correto no banco de dados.
  * Exibição correta no front-end.
* **Testes de Interface:**

  * Usabilidade e acessibilidade.
  * Layout responsivo em diferentes dispositivos.

---

## ⚠️ Gestão de Riscos

| Risco                        | Impacto | Mitigação                                         |
| ---------------------------- | ------- | ------------------------------------------------- |
| Falha na comunicação MQTT    | Alto    | Reconexão automática no ESP32                     |
| Internet instável do usuário | Médio   | Buffer local de dados e envio posterior           |
| Sobrecarga de requisições    | Alto    | Otimização do backend e escalabilidade horizontal |

---

## 📈 Roadmap

| Sprint   | Entregas                                    |
| -------- | ------------------------------------------- |
| Sprint 1 | Configuração dos sensores e integração MQTT |
| Sprint 2 | Back-end com Django e banco de dados        |
| Sprint 3 | Interface básica com React                  |
| Sprint 4 | Visualização de dados históricos            |
| Sprint 5 | Sistema de alertas e testes                 |

---

## 🧑‍💻 Equipe

* **Jardiana Galvão** – Gerente de Projeto e Desenvolvedora
* \[Demais integrantes do grupo, se aplicável]

---

## 🔗 Recursos

* [[Repositório GitHub (se houver)](https://github.com/)](https://github.com/)
* [[Documentação do MQTT](https://mqtt.org/)](https://mqtt.org/)
* [[VLibras (se integrado ao projeto)](https://www.gov.br/governodigital/pt-br/vlibras)](https://www.gov.br/governodigital/pt-br/vlibras)

---

Se quiser, posso adaptar para um template markdown para GitHub ou estruturar isso para Notion com links internos. Deseja isso?<html>
<body>
<!--StartFragment--><html><head></head><body><p>Claro! Aqui está um exemplo de estrutura de <strong>wiki para o projeto AcquaSense</strong>, que pode ser usado em plataformas como GitHub, Notion, Confluence ou similares:</p>
<hr>
<h1>🌊 Welcome to the AcquaSense Wiki!</h1>
<h2>📘 Visão Geral</h2>
<p><strong>AcquaSense</strong> é uma solução inteligente de monitoramento de consumo de água baseada em IoT, projetada para promover o uso consciente e sustentável desse recurso. Com sensores conectados via protocolo MQTT, um back-end robusto em Django e uma interface amigável em React, a plataforma oferece visualização em tempo real, histórico de uso e alertas para vazamentos ou picos de consumo.</p>
<hr>
<h2>🔧 Arquitetura do Sistema</h2>
<p><strong>Componentes principais:</strong></p>
<ul>
<li>
<p><strong>Sensor IoT (ESP32):</strong> coleta dados de consumo hídrico.</p>
</li>
<li>
<p><strong>Broker MQTT (HiveMQ):</strong> realiza a comunicação entre os sensores e o back-end.</p>
</li>
<li>
<p><strong>Back-end (Django):</strong> armazena e processa os dados recebidos.</p>
</li>
<li>
<p><strong>Front-end (React):</strong> exibe os dados de forma interativa para o usuário final.</p>
</li>
</ul>
<p><strong>Tópico MQTT:</strong> <code inline="">teste/acquasense</code><br>
<strong>Porta:</strong> 8884 (TLS/SSL habilitado)</p>
<hr>
<h2>✅ Requisitos</h2>
<h3>Requisitos Funcionais:</h3>
<ul>
<li>
<p>Coletar dados de consumo em tempo real.</p>
</li>
<li>
<p>Exibir dados históricos por período.</p>
</li>
<li>
<p>Enviar alertas em caso de consumo anômalo.</p>
</li>
<li>
<p>Cadastro e autenticação de usuários.</p>
</li>
</ul>
<h3>Requisitos Não Funcionais:</h3>
<ul>
<li>
<p>Alta disponibilidade do sistema.</p>
</li>
<li>
<p>Interface responsiva e acessível.</p>
</li>
<li>
<p>Conectividade segura entre dispositivos.</p>
</li>
</ul>
<hr>
<h2>🧪 Plano de Testes</h2>
<ul>
<li>
<p><strong>Testes de Integração:</strong></p>
<ul>
<li>
<p>Comunicação ESP32 &lt;-&gt; MQTT.</p>
</li>
<li>
<p>MQTT &lt;-&gt; Back-end (via Django).</p>
</li>
</ul>
</li>
<li>
<p><strong>Testes de Validação:</strong></p>
<ul>
<li>
<p>Armazenamento correto no banco de dados.</p>
</li>
<li>
<p>Exibição correta no front-end.</p>
</li>
</ul>
</li>
<li>
<p><strong>Testes de Interface:</strong></p>
<ul>
<li>
<p>Usabilidade e acessibilidade.</p>
</li>
<li>
<p>Layout responsivo em diferentes dispositivos.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>⚠️ Gestão de Riscos</h2>

Risco | Impacto | Mitigação
-- | -- | --
Falha na comunicação MQTT | Alto | Reconexão automática no ESP32
Internet instável do usuário | Médio | Buffer local de dados e envio posterior
Sobrecarga de requisições | Alto | Otimização do backend e escalabilidade horizontal


<hr>
<h2>🧑‍💻 Equipe</h2>
<ul>
<li>
<p><strong>Jardiana Galvão</strong> – Gerente de Projeto e Desenvolvedora</p>
</li>
<li>
<p>[Demais integrantes do grupo, se aplicável]</p>
</li>
</ul>
<hr>
<h2>🔗 Recursos</h2>
<ul>
<li>
<p><a href="https://github.com/">Repositório GitHub (se houver)</a></p>
</li>
<li>
<p><a href="https://mqtt.org/">Documentação do MQTT</a></p>
</li>
<li>
<p><a href="https://www.gov.br/governodigital/pt-br/vlibras">VLibras (se integrado ao projeto)</a></p>
</li>
</ul>
<hr>
<p>Se quiser, posso adaptar para um template markdown para GitHub ou estruturar isso para Notion com links internos. Deseja isso?</p></body></html><!--EndFragment-->
</body>
</html>Claro! Aqui está um exemplo de estrutura de **wiki para o projeto AcquaSense**, que pode ser usado em plataformas como GitHub, Notion, Confluence ou similares:

---

# 🌊 Welcome to the AcquaSense Wiki!

## 📘 Visão Geral

**AcquaSense** é uma solução inteligente de monitoramento de consumo de água baseada em IoT, projetada para promover o uso consciente e sustentável desse recurso. Com sensores conectados via protocolo MQTT, um back-end robusto em Django e uma interface amigável em React, a plataforma oferece visualização em tempo real, histórico de uso e alertas para vazamentos ou picos de consumo.

---

## 🔧 Arquitetura do Sistema

**Componentes principais:**

* **Sensor IoT (ESP32):** coleta dados de consumo hídrico.
* **Broker MQTT (HiveMQ):** realiza a comunicação entre os sensores e o back-end.
* **Back-end (Django):** armazena e processa os dados recebidos.
* **Front-end (React):** exibe os dados de forma interativa para o usuário final.

**Tópico MQTT:** `teste/acquasense`
**Porta:** 8884 (TLS/SSL habilitado)

---

## ✅ Requisitos

### Requisitos Funcionais:

* Coletar dados de consumo em tempo real.
* Exibir dados históricos por período.
* Enviar alertas em caso de consumo anômalo.
* Cadastro e autenticação de usuários.

### Requisitos Não Funcionais:

* Alta disponibilidade do sistema.
* Interface responsiva e acessível.
* Conectividade segura entre dispositivos.

---

## 🧪 Plano de Testes

* **Testes de Integração:**

  * Comunicação ESP32 <-> MQTT.
  * MQTT <-> Back-end (via Django).
* **Testes de Validação:**

  * Armazenamento correto no banco de dados.
  * Exibição correta no front-end.
* **Testes de Interface:**

  * Usabilidade e acessibilidade.
  * Layout responsivo em diferentes dispositivos.

---

## ⚠️ Gestão de Riscos

| Risco                        | Impacto | Mitigação                                         |
| ---------------------------- | ------- | ------------------------------------------------- |
| Falha na comunicação MQTT    | Alto    | Reconexão automática no ESP32                     |
| Internet instável do usuário | Médio   | Buffer local de dados e envio posterior           |
| Sobrecarga de requisições    | Alto    | Otimização do backend e escalabilidade horizontal |

---

## 📈 Roadmap

| Sprint   | Entregas                                    |
| -------- | ------------------------------------------- |
| Sprint 1 | Configuração dos sensores e integração MQTT |
| Sprint 2 | Back-end com Django e banco de dados        |
| Sprint 3 | Interface básica com React                  |
| Sprint 4 | Visualização de dados históricos            |
| Sprint 5 | Sistema de alertas e testes                 |

---

## 🧑‍💻 Equipe

* **Jardiana Galvão** – Gerente de Projeto e Desenvolvedora
* \[Demais integrantes do grupo, se aplicável]

---

## 🔗 Recursos

* [[Repositório GitHub (se houver)](https://github.com/)](https://github.com/)
* [[Documentação do MQTT](https://mqtt.org/)](https://mqtt.org/)
* [[VLibras (se integrado ao projeto)](https://www.gov.br/governodigital/pt-br/vlibras)](https://www.gov.br/governodigital/pt-br/vlibras)

---

Se quiser, posso adaptar para um template markdown para GitHub ou estruturar isso para Notion com links internos. Deseja isso?