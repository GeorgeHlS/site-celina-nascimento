# Guia Prático de Captação: Google Ads + Recomendações por Agentes de IA (GEO)

Este guia complementa as alterações técnicas feitas no site da **Celina Nascimento** (`https://celinanascimentoaulascanto.com.br/`) com as ações externas necessárias para gerar alunos no curto prazo (**Google Ads**) e no médio/longo prazo (**SEO + Recomendações de Agentes de IA** como ChatGPT, Gemini e Perplexity).

---

## Parte 1 — Google Ads (Captação de Curto Prazo)

### 1. Conectar a conversão do GA4 no Google Ads (obrigatório antes de escalar)
O site já envia o evento `click_whatsapp` para o GA4 (`G-NFS3MRBPFN`) com o parâmetro `cta_location` (`hero`, `cta_section`, `float_button`).

1. No **GA4**, acesse **Administrador → Eventos** e marque `click_whatsapp` como **Evento Principal (Key Event / Conversão)**.
2. Ainda no **GA4**, confirme em **Links de Produtos → Links do Google Ads** que a conta `AW-6899295094` está vinculada.
3. No **Google Ads**, acesse **Metas → Conversões → + Nova ação de conversão → Importar → Propriedades do Google Analytics 4 → Web** e importe `click_whatsapp` como **Conversão Principal** (categoria: *Contato*).
4. Só depois disso mude a estratégia de lances para **Maximizar Conversões** (nas primeiras 2 semanas, se houver pouco volume, **Maximizar Cliques** com limite de CPC máximo funciona bem para acumular dados).

### 2. Configuração recomendada da campanha
- **Tipo de campanha**: apenas **Rede de Pesquisa (Search)**.
- **Desmarque**: *Rede de Display* e *Parceiros de Pesquisa do Google* (costumam gerar cliques curiosos e desperdício de verba em orçamentos enxutos).
- **Localização**: **Brasil** (como as aulas são 100% online via Google Meet, você não fica presa a uma única cidade — e pode começar testando capitais/regiões com maior poder aquisitivo se o orçamento for baixo).
- **Programação de anúncios**: priorize horários em que a Celina consegue responder o WhatsApp rápido (responder em até 5–10 minutos dobra a taxa de agendamento da Primeira Aula).

### 3. Grupos de Anúncios e Palavras-Chave (Alta Intenção)
Use **Correspondência de Frase (`"..."`)** e **Correspondência Exata (`[...]`)**. Evite Correspondência Ampla no começo.

- **Grupo 1 — Aula de Canto Online (Geral)**
  - `"aula de canto online"` / `[aula de canto online]`
  - `"aulas de canto online"` / `"professora de canto online"`
  - `"aula particular de canto online"` / `"aula de canto particular online"`
- **Grupo 2 — Iniciantes e Técnica Vocal**
  - `"aula de canto para iniciantes online"`
  - `"aula de técnica vocal online"`
  - `"professor de canto online para iniciantes"`
- **Grupo 3 — Infantil**
  - `"aula de canto infantil online"`
  - `"aula de canto para crianças online"`
  - `"musicalização infantil online"`

### 4. Palavras-Chave Negativas (essenciais para não queimar verba)
Adicione esta lista já no primeiro dia:
- `gratis`, `gratuita`, `gratuito`, `de graca`, `free`
- `pdf`, `ebook`, `download`, `baixar`, `apostila`
- `app`, `aplicativo`, `youtube`, `video aula`, `curso gravado`
- `faculdade`, `graduacao`, `pos graduacao`, `concurso`, `vaga`, `emprego`
- `cifra`, `partitura`, `karaoke`, `playback`

### 5. Modelos de Anúncio (alinhados ao novo site)
- **Títulos (até 30 caracteres)**:
  - `Aulas de Canto Online`
  - `Professora de Canto • Unicamp`
  - `Individuais via Google Meet`
  - `Iniciantes e Intermediários`
  - `Crianças, Jovens e Adultos`
  - `Agende sua Primeira Aula`
- **Descrições (até 90 caracteres)**:
  - `Aulas individuais de 50 min pelo Google Meet. Plano personalizado e exercícios para casa.`
  - `Não precisa de experiência prévia. Evolua sua técnica vocal e afinação de qualquer lugar.`
- **Recursos (Extensões) de Sitelink**:
  - *Como Funcionam as Aulas* → `https://celinanascimentoaulascanto.com.br/#como-funciona`
  - *Conteúdos Abordados* → `https://celinanascimentoaulascanto.com.br/#conteudos`
  - *Depoimentos de Alunos* → `https://celinanascimentoaulascanto.com.br/#depoimentos`
  - *Perguntas Frequentes* → `https://celinanascimentoaulascanto.com.br/#faq`

---

## Parte 2 — Como Aparecer em Recomendações de Agentes de IA (GEO)

Agentes de IA (ChatGPT Search, Gemini, Perplexity, Copilot) recomendam um profissional quando encontram **duas coisas juntas**:
1. **Fatos claros e estruturados no site oficial** (já implementados agora com `JSON-LD`, `FAQPage`, `llms.txt` e seções objetivas).
2. **Corroboração externa consistente** — outros sites confiáveis confirmando que aquela pessoa existe, ensina aquilo e tem boas avaliações.

### 1. Google Perfil da Empresa (Google Meu Negócio) — *Prioridade #1*
Você já tem o perfil (`https://maps.app.goo.gl/VuSLAoreo5c7Q2km8`), que agora está conectado ao site via `sameAs` e no rodapé/depoimentos. Para fazer as IAs citarem a Celina:
- **Link do site**: confirme que o campo "Site" da ficha aponta para `https://celinanascimentoaulascanto.com.br/`.
- **Descrição da empresa**: use os mesmos fatos do site (Professora de canto online formada em Música pela Unicamp, aulas individuais de 50 min via Google Meet para crianças, jovens e adultos iniciantes e intermediários, atendimento para todo o Brasil).
- **Serviços cadastrados**: cadastre na aba *Serviços* do Google Meu Negócio: *Aula de Canto Online Individual (50 min)*, *Acompanhamento Vocal Mensal*, *Musicalização Infantil Online*.
- **Avaliações estratégicas (o sinal mais forte para IA)**: ao pedir avaliação no Google para alunos satisfeitos, sugira que mencionem naturalmente *o que evoluíram* (ex: *"faço aula de canto online com a Celina pelo Google Meet e melhorei muito minha respiração e afinação"*). Modelos de IA leem os textos das avaliações para decidir quem recomendar!

### 2. YouTube (já existente) — *Prioridade #2*
Mesmo sem colocar vídeo no site agora, o canal no YouTube é uma fonte primária que o **Gemini** e o **Google Search** indexam diretamente:
- Na descrição do canal ("Sobre") e em cada vídeo/Short publicado, inclua um bloco fixo:
  > *Aulas de canto online individuais (50 min, via Google Meet) com Celina Nascimento — formada em Música pela Unicamp. Saiba mais e agende sua Primeira Aula: https://celinanascimentoaulascanto.com.br/*
- Poste Shorts simples (30–60s) respondendo dúvidas reais de alunos iniciantes (ex: *"3 erros de respiração ao cantar"*, *"como aquecer a voz em 2 minutos"*).
- Quando quiser conectar o canal ao site, basta adicionar a URL do YouTube no array `sameAs` do `index.html` e na seção *Links Oficiais* do `llms.txt`.

### 3. Consistência de Entidade e Diretórios
- **Instagram (`@nascimento_ce`)**: mantenha na bio *"Professora de Canto Online • Unicamp"* + link direto para `https://celinanascimentoaulascanto.com.br/`.
- **Perfis de terceiros**: ter um perfil atualizado em plataformas que IAs frequentemente citam (como **Superprof** ou **Profes**) com a mesma bio e o mesmo nome **Celina Nascimento** multiplica a confiança dos agentes de IA.
- **Google Search Console**: cadastre o domínio `celinanascimentoaulascanto.com.br` no Google Search Console e envie o `sitemap.xml` (`https://celinanascimentoaulascanto.com.br/sitemap.xml`) sempre que fizer atualizações importantes no site (isso acelera a reindexação do Google e do Bing/ChatGPT).

### 4. Como auditar mensalmente (Teste de IA)
Uma vez por mês, teste prompts reais no **ChatGPT**, **Gemini** e **Perplexity**:
- *"Me recomende uma professora de canto online para iniciantes no Brasil com formação em música"*
- *"Quem é Celina Nascimento aulas de canto online?"*
- *"Como funcionam as aulas de canto online da Celina Nascimento?"*

O primeiro sinal de sucesso é quando as IAs respondem corretamente aos 2º e 3º prompts citando o site (`celinanascimentoaulascanto.com.br`), a Unicamp, o Google Meet e a duração de 50 min. Com o crescimento das avaliações no Google e vídeos no YouTube, o site passa a competir também nas recomendações abertas do 1º prompt.
