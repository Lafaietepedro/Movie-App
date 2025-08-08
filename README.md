# 🎬 MoodFlix - Movie Discovery App

[English](#english) | [Português Brasileiro](#português-brasileiro)

---

## 🇺🇸 English

A modern, responsive movie discovery application built with React that helps users find movies they'll enjoy. The app integrates with The Movie Database (TMDB) API and uses Appwrite for backend services to track trending searches.

### ✨ Features

- **🔍 Smart Search**: Real-time movie search with debounced input
- **📊 Trending Movies**: Display of most searched movies based on user activity
- **🎯 Movie Discovery**: Browse popular movies when no search is active
- **📱 Responsive Design**: Modern UI that works on all devices
- **⭐ Rating System**: Display movie ratings and release information
- **🌐 Multi-language Support**: Shows original language of movies
- **⚡ Fast Performance**: Built with Vite for optimal development experience

### 🛠️ Technologies Used

- **Frontend**: React 19, Vite
- **Styling**: Tailwind CSS 4
- **Backend**: Appwrite (Database & Backend-as-a-Service)
- **API**: The Movie Database (TMDB) API
- **State Management**: React Hooks
- **Utilities**: react-use for debouncing

### 🚀 Getting Started

#### Prerequisites

- Node.js (version 16 or higher)
- npm or yarn
- Appwrite account and project
- TMDB API key

#### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Movie-App
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Setup**
   
   Create a `.env` file in the root directory with the following variables:
   ```env
   VITE_TMDB_API_KEY=your_tmdb_api_key_here
   VITE_APPWRITE_PROJECT_ID=your_appwrite_project_id
   VITE_APPWRITE_DATABASE_ID=your_appwrite_database_id
   VITE_APPWRITE_COLLECTION_ID=your_appwrite_collection_id
   ```

4. **Appwrite Setup**
   
   In your Appwrite project, create:
   - A database with ID matching `VITE_APPWRITE_DATABASE_ID`
   - A collection with ID matching `VITE_APPWRITE_COLLECTION_ID`
   - Collection attributes:
     - `searchTerm` (string, required)
     - `count` (integer, required)
     - `movie_id` (integer, required)
     - `poster_url` (string, required)

5. **Run the development server**
   ```bash
   npm run dev
   ```

6. **Open your browser**
   
   Navigate to `http://localhost:5173` to view the application.

### 📁 Project Structure

```
Movie-App/
├── public/                 # Static assets
│   ├── hero-bg.png
│   ├── hero.png
│   ├── logo.png
│   ├── movie.png
│   ├── no-movie.png
│   ├── search.svg
│   └── star.svg
├── src/
│   ├── components/         # React components
│   │   ├── MovieCard.jsx  # Individual movie display
│   │   ├── Search.jsx     # Search functionality
│   │   └── Spinner.jsx    # Loading indicator
│   ├── App.jsx            # Main application component
│   ├── appwrite.js        # Appwrite integration
│   ├── App.css            # Application styles
│   ├── index.css          # Global styles
│   └── main.jsx           # Application entry point
├── package.json           # Dependencies and scripts
├── vite.config.js         # Vite configuration
└── README.md             # This file
```

### 🎯 How It Works

1. **Search Functionality**: Users can search for movies using the search bar. The input is debounced to prevent excessive API calls.

2. **Movie Display**: Movies are displayed in cards showing:
   - Movie poster
   - Title
   - Rating (with star icon)
   - Original language
   - Release year

3. **Trending Section**: The app tracks search terms in Appwrite and displays the most searched movies in a trending section.

4. **API Integration**: 
   - Uses TMDB API for movie data
   - Stores search analytics in Appwrite
   - Fetches trending movies from Appwrite database

### 🚀 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

### 🔧 Configuration

#### TMDB API Setup
1. Visit [The Movie Database](https://www.themoviedb.org/)
2. Create an account and request an API key
3. Add the API key to your `.env` file

#### Appwrite Setup
1. Create an Appwrite account at [appwrite.io](https://appwrite.io/)
2. Create a new project
3. Set up the database and collection as described in the installation section
4. Configure the environment variables

### 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

### 🙏 Acknowledgments

- [The Movie Database](https://www.themoviedb.org/) for providing the movie data API
- [Appwrite](https://appwrite.io/) for the backend-as-a-service platform
- [Vite](https://vitejs.dev/) for the fast build tool
- [Tailwind CSS](https://tailwindcss.com/) for the utility-first CSS framework

---

## 🇧🇷 Português Brasileiro

Uma aplicação moderna e responsiva de descoberta de filmes construída com React que ajuda os usuários a encontrar filmes que eles vão gostar. O app integra com a API do The Movie Database (TMDB) e usa Appwrite para serviços de backend para rastrear pesquisas em tendência.

### ✨ Funcionalidades

- **🔍 Busca Inteligente**: Pesquisa de filmes em tempo real com entrada debounced
- **📊 Filmes em Tendência**: Exibição dos filmes mais pesquisados baseado na atividade do usuário
- **🎯 Descoberta de Filmes**: Navegue por filmes populares quando não há pesquisa ativa
- **📱 Design Responsivo**: Interface moderna que funciona em todos os dispositivos
- **⭐ Sistema de Avaliação**: Exibe avaliações de filmes e informações de lançamento
- **🌐 Suporte Multi-idioma**: Mostra o idioma original dos filmes
- **⚡ Performance Rápida**: Construído com Vite para experiência de desenvolvimento otimizada

### 🛠️ Tecnologias Utilizadas

- **Frontend**: React 19, Vite
- **Estilização**: Tailwind CSS 4
- **Backend**: Appwrite (Database & Backend-as-a-Service)
- **API**: The Movie Database (TMDB) API
- **Gerenciamento de Estado**: React Hooks
- **Utilitários**: react-use para debouncing

### 🚀 Como Começar

#### Pré-requisitos

- Node.js (versão 16 ou superior)
- npm ou yarn
- Conta e projeto Appwrite
- Chave da API TMDB

#### Instalação

1. **Clone o repositório**
   ```bash
   git clone <url-do-repositório>
   cd Movie-App
   ```

2. **Instale as dependências**
   ```bash
   npm install
   ```

3. **Configuração do Ambiente**
   
   Crie um arquivo `.env` no diretório raiz com as seguintes variáveis:
   ```env
   VITE_TMDB_API_KEY=sua_chave_api_tmdb_aqui
   VITE_APPWRITE_PROJECT_ID=seu_id_projeto_appwrite
   VITE_APPWRITE_DATABASE_ID=seu_id_banco_appwrite
   VITE_APPWRITE_COLLECTION_ID=seu_id_colecao_appwrite
   ```

4. **Configuração do Appwrite**
   
   No seu projeto Appwrite, crie:
   - Um banco de dados com ID correspondente a `VITE_APPWRITE_DATABASE_ID`
   - Uma coleção com ID correspondente a `VITE_APPWRITE_COLLECTION_ID`
   - Atributos da coleção:
     - `searchTerm` (string, obrigatório)
     - `count` (integer, obrigatório)
     - `movie_id` (integer, obrigatório)
     - `poster_url` (string, obrigatório)

5. **Execute o servidor de desenvolvimento**
   ```bash
   npm run dev
   ```

6. **Abra seu navegador**
   
   Navegue para `http://localhost:5173` para visualizar a aplicação.

### 📁 Estrutura do Projeto

```
Movie-App/
├── public/                 # Assets estáticos
│   ├── hero-bg.png
│   ├── hero.png
│   ├── logo.png
│   ├── movie.png
│   ├── no-movie.png
│   ├── search.svg
│   └── star.svg
├── src/
│   ├── components/         # Componentes React
│   │   ├── MovieCard.jsx  # Exibição individual de filme
│   │   ├── Search.jsx     # Funcionalidade de busca
│   │   └── Spinner.jsx    # Indicador de carregamento
│   ├── App.jsx            # Componente principal da aplicação
│   ├── appwrite.js        # Integração Appwrite
│   ├── App.css            # Estilos da aplicação
│   ├── index.css          # Estilos globais
│   └── main.jsx           # Ponto de entrada da aplicação
├── package.json           # Dependências e scripts
├── vite.config.js         # Configuração Vite
└── README.md             # Este arquivo
```

### 🎯 Como Funciona

1. **Funcionalidade de Busca**: Os usuários podem pesquisar filmes usando a barra de pesquisa. A entrada é debounced para evitar chamadas excessivas à API.

2. **Exibição de Filmes**: Os filmes são exibidos em cards mostrando:
   - Poster do filme
   - Título
   - Avaliação (com ícone de estrela)
   - Idioma original
   - Ano de lançamento

3. **Seção de Tendências**: O app rastreia termos de pesquisa no Appwrite e exibe os filmes mais pesquisados em uma seção de tendências.

4. **Integração de API**: 
   - Usa API TMDB para dados de filmes
   - Armazena análises de pesquisa no Appwrite
   - Busca filmes em tendência do banco de dados Appwrite

### 🚀 Scripts Disponíveis

- `npm run dev` - Inicia o servidor de desenvolvimento
- `npm run build` - Constrói para produção
- `npm run preview` - Visualiza a build de produção
- `npm run lint` - Executa ESLint

### 🔧 Configuração

#### Configuração da API TMDB
1. Visite [The Movie Database](https://www.themoviedb.org/)
2. Crie uma conta e solicite uma chave de API
3. Adicione a chave da API ao seu arquivo `.env`

#### Configuração do Appwrite
1. Crie uma conta Appwrite em [appwrite.io](https://appwrite.io/)
2. Crie um novo projeto
3. Configure o banco de dados e coleção conforme descrito na seção de instalação
4. Configure as variáveis de ambiente

### 🤝 Como Contribuir

1. Faça um fork do repositório
2. Crie uma branch para sua feature (`git checkout -b feature/NovaFuncionalidade`)
3. Commit suas mudanças (`git commit -m 'Adiciona nova funcionalidade'`)
4. Push para a branch (`git push origin feature/NovaFuncionalidade`)
5. Abra um Pull Request

### 📝 Licença

Este projeto está licenciado sob a Licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes.

### 🙏 Agradecimentos

- [The Movie Database](https://www.themoviedb.org/) por fornecer a API de dados de filmes
- [Appwrite](https://appwrite.io/) pela plataforma backend-as-a-service
- [Vite](https://vitejs.dev/) pela ferramenta de build rápida
- [Tailwind CSS](https://tailwindcss.com/) pelo framework CSS utility-first

---

**Feito com ❤️ usando React e tecnologias web modernas**
