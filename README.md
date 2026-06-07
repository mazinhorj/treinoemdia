# 🏋️‍♂️ TreinoEmDia

Um aplicativo Android nativo desenvolvido em Java para controle de treinos, evolução de medidas corporais e gamificação da rotina de atividades físicas. Chega de carregar fichas de papel na academia! O app funciona 100% offline, priorizando a privacidade e a agilidade durante o treino.

---

## 🚀 Funcionalidades Principais (Escopo do Projeto)

### 1. Ficha de Treino Digital Inteligente
* **Gestão de Exercícios:** Cadastro de atividades com séries, repetições e carga atual.
* **Identificação de Maquinário:** Campo opcional para inserir o número do equipamento/máquina da academia, facilitando a localização em dias de pico.
* **Cronômetro de Pausa Integrado:** Botões de acesso rápido para contagem regressiva de descanso (1 min / 2 min) com feedback visual/sonoro.

### 2. Histórico e Análise de Dados
* **Check-ins & Séries:** Registro temporal de quando o usuário treinou e quais séries foram marcadas como concluídas ("Tá Pago!").
* **Fotos de Progresso:** Vinculo de fotos tiradas localmente aos dias de treino para acompanhamento visual da consistência.

### 3. Avaliação Física & Gráficos Analíticos
* **Histórico de Medidas:** Registro periódico de peso, altura, idade dinâmica e circunferências corporais (braços, pernas, cintura, peitoral).
* **Gráficos de Evolução (UX Guard):** Renderização visual das métricas ao longo do tempo através da biblioteca *MPAndroidChart*. O gráfico possui uma regra de negócio que exige no mínimo 2 registros antes de ser exibido, evitando telas em branco.

### 4. Personalização e Gamificação (Streak)
* **Onboarding:** Tela de boas-vindas na primeira inicialização para coletar o nome/apelido do usuário e os dias da semana pretendidos para treino.
* **Contador de Ofensiva Inteligente:** Contador de dias seguidos (*streak*) que não penaliza o usuário em seus dias de descanso programados.
* **Armazenamento Leve:** Uso de `SharedPreferences` para preferências locais e persistência ágil de dados de configuração.

---

## 🛠️ Stack Tecnológica & Arquitetura

* **Linguagem:** Java
* **Ambiente de Desenvolvimento:** Android Studio
* **Persistência de Dados Local:** SQLite / Room Database (Arquitetura limpa para queries assíncronas)
* **Preferências Globais:** SharedPreferences
* **Interface Gráfica (UI):** XML (ConstraintLayout, RecyclerView, CardView, Spinners)
* **Bibliotecas de Terceiros:**
    * *MPAndroidChart:* Para plotagem dos gráficos de linha de evolução física.
    * *Glide / Picasso:* Para carregamento e otimização das fotos dos treinos guardadas localmente.

---

## 📁 Estrutura de Banco de Dados Sugerida (Modelo Entidade-Relacionamento)

* `exercicios`: Cadastro base dos exercícios (Contém o número opcional da máquina).
* `checkins`: Registro da sessão de treino diária (Armazena a data e o caminho local da foto).
* `checks_exercicios`: Detalhamento de quais séries e cargas foram feitas no check-in atual.
* `avaliacoes_fisicas` & `medidas_corporais`: Dados antropométricos históricos do usuário para os gráficos.

---

## 🔮 Roadmap / Futuras Implementações
* [ ] Integração com o Google AdMob para monetização através de anúncios discretos (Banners/Intersticiais).
* [ ] Publicação oficial na Google Play Store.


## 📄 Licença

Este projeto é de uso pessoal e educacional. Todos os direitos de distribuição comercial na Google Play Store são reservados ao desenvolvedor.