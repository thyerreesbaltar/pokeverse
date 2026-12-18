# <p align="center">⚡ Pokeverse ⚡</p>

<p align="center">
  <em>O universo interativo definitivo para treinadores e entusiastas de Pokémon!</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Angular-18-DD0031?style=for-the-badge&logo=angular&logoColor=white" alt="Angular 18" />
  <img src="https://img.shields.io/badge/TypeScript-5.5-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/SCSS-Hotpink?style=for-the-badge&logo=sass&logoColor=white" alt="SCSS" />
  <img src="https://img.shields.io/badge/PokeAPI-Consumo_de_Dados-EF5350?style=for-the-badge&logo=pokemon&logoColor=white" alt="PokeAPI" />
  <img src="https://img.shields.io/badge/SweetAlert2-Interatividade-9C27B0?style=for-the-badge" alt="SweetAlert2" />
</p>

---

## 📖 Sobre o Projeto

O **Pokeverse** é uma Single Page Application (SPA) moderna, fluida e responsiva criada para quem ama o universo Pokémon. Além de funcionar como uma enciclopédia completa de monstrinhos de bolso com busca e detalhes aprofundados, a aplicação oferece uma central de entretenimento com mini-jogos temáticos desafiadores.

---

## 🌟 Principais Recursos

### 🔍 1. Pokédex Interativa
- **Navegação Contínua:** Listagem de Pokémons com *Infinite Scroll* otimizado.
- **Cards Dinâmicos:** Exibição com numeração, sprites de alta qualidade e identificação visual por tipos (Fogo, Água, Grama, Elétrico, etc.).
- **Modal de Detalhes:** Ao clicar em qualquer card, um modal rico em detalhes é aberto com:
  - Sprite em destaque e nome oficial.
  - Número da Pokédex nacional (`n.º`).
  - Badges dos tipos elementais.
  - Descrição da Pokédex (Lore e curiosidades).
  - Atributos físicos (altura e peso).

### 🎮 2. Mini-Jogos Temáticos

| Mini-Jogo | Descrição | Destaques |
| :--- | :--- | :--- |
| ❓ **Qual é esse Pokémon?** | Inspirado na clássica transição do anime dos anos 90/2000! Adivinhe qual criatura está oculta sob a silhueta misteriosa. | • Sistema de até **5 dicas progressivas**<br>• Contador de tentativas<br>• Revelação animada e feedback instantâneo |
| 🧠 **PokéMemória (Jogo da Memória)** | Encontre os pares correspondentes dos Pokémons antes que o tempo acabe! | • **3 Níveis de dificuldade**<br>• Efeito visual 3D *flip card*<br>• Temporizador dinâmico desafiador |
| 🎯 **PokéQuiz** | Teste seus conhecimentos e descubra se você realmente tem o que é preciso para ser um Mestre Pokémon! | • Perguntas temáticas de múltipla escolha<br>• Barra de progresso e indicador de pontuação<br>• Opção de rever respostas e jogar novamente |

---

## 🛠️ Tecnologias e Ferramentas

- **[Angular 18](https://angular.dev/):** Utilização dos recursos mais recentes do Angular, incluindo *Standalone Components*, *Signals* reativos e diretivas customizadas.
- **[Angular CDK & Material](https://material.angular.io/):** Componentes de acessibilidade, tooltips e rolagem virtual infinita.
- **[TypeScript](https://www.typescriptlang.org/):** Tipagem forte e interfaces estruturadas para garantir previsibilidade e escalabilidade no código.
- **[SCSS](https://sass-lang.com/):** Estilização modularizada com variáveis globais de paleta de cores temática.
- **[SweetAlert2](https://sweetalert2.github.io/):** Modais elegantes e animações de comemoração nas vitórias dos mini-jogos.
- **[PokeAPI](https://pokeapi.co/):** Integração via requisições HTTP para obtenção em tempo real de sprites, dados e especificações dos Pokémons.

---

## 📂 Estrutura de Pastas

```text
src/app/
├── components/          # Componentes reutilizáveis (cards, modal, header, loading, timers)
│   ├── card-pokemon/
│   ├── modal-pokemon/
│   ├── temporizador/
│   └── ...
├── core/                # Serviços HTTP (PokeAPI), diretivas (Infinite Scroll) e tipagens
│   ├── directives/
│   ├── services/
│   └── types/
└── pages/               # Páginas e Mini-jogos da aplicação
    ├── pokedex/         # Lista da Pokédex
    ├── qual-pokemon/    # Mini-jogo "Quem é esse Pokémon?"
    ├── pokemoria/       # Mini-jogo da memória
    └── quiz-pokemon/    # PokéQuiz interativo
```

---

## 🚀 Como Executar o Projeto

### 📋 Pré-requisitos

Certifique-se de ter instalado em seu ambiente:
- [Node.js](https://nodejs.org/) (versão LTS recomendada: 18.x ou 20.x)
- [Angular CLI](https://angular.dev/tools/cli) (versão 18+)

```bash
npm install -g @angular/cli
```

### 💻 Passo a Passo

1. **Clone o repositório:**
   ```bash
   git clone git@github.com:thyerreesbaltar/pokeverse.git
   ```

2. **Acesse a pasta do projeto:**
   ```bash
   cd pokeverse
   ```

3. **Instale as dependências:**
   ```bash
   npm install
   ```

4. **Inicie o servidor de desenvolvimento:**
   ```bash
   ng serve
   ```
   *(ou `npm start`)*

5. **Acesse no navegador:**
   Abra [http://localhost:4200/](http://localhost:4200/) para explorar o Pokeverse!

---

## 💡 Próximas Atualizações (Roadmap)

- [ ] Armazenamento em cache para otimização de requisições à PokeAPI.
- [ ] Internacionalização (i18n) para múltiplos idiomas.
- [ ] Sistema de Pokémons favoritos salvo localmente.
- [ ] Modo escuro / alternância de temas.

---

<p align="center">
  Desenvolvido com ⚡ e ❤️ por <strong>Thyerre Baltar</strong>.
</p>
