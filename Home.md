<html>
<body>
<!--StartFragment--><html><head></head><body><p>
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
<p><strong>Jardiana Galvão</strong> – Gerente de Projeto e Analista de Requisitos</p>
</li>
<li>
<p><strong>Saul Santos</strong> – Desenvolvedor Backend e Especialista em Integração de Sistemas</p>
</li>
<li>
<p><strong>Lucas Ferreira</strong> – Desenvovledor Fronend e Analista de Testes</p>
</li>
<li>
<p><strong>Anna Maria</strong> – Designer UX/UI e Pesquisadora de Experiência do Usuário</p>
</li>
<li>
<p><strong>Leone Fernandes</strong> – Designer UX/UI e Facilitador de Testes de Usabilidade</p>
</li>
</ul>
<hr>
<h2>🔗 Recursos</h2>
<ul>
<li>
<p><a href="https://github.com//LcasFerrei/AcquaSense">Repositório GitHub </a></p>
</li>
<li>
<p><a href="https://www.hivemq.com/blog/how-to-get-started-with-mqtt">Documentação do MQTT</a></p>
</li>
<li>
</li>
</ul>
<hr>
</body>
