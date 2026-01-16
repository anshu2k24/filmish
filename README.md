# 🎬 Filmish

Filmish is an advanced movie recommendation engine that prioritizes thematic resonance over simple genre tags. By analyzing your Trakt.tv history, Filmish uses high-performance web crawling (Crawl4AI) and LLM-driven semantic extraction (Llama 3) to build a "Vibe Profile" that understands the specific moods, aesthetics, and tropes you actually enjoy.

## 🧠 The "Vibe-First" Architecture

Filmish operates as a multi-stage AI pipeline:

1. **Ingestion**: Real-time synchronization with Trakt.tv watch history via OAuth 2.0.
2. **Extraction**: Crawling deep metadata (themes, critiques, and plot nuances) using Crawl4AI.
3. **Embedding**: Passing raw metadata through Llama 3 to generate high-dimensional semantic vectors.
4. **Discovery**: Calculating cosine similarity between user "Vibe Vectors" and global film indices to recommend hidden gems.

## 🛠️ Tech Stack

- **Core**: Python 3.10, Docker, Jupyter Lab
- **AI/ML**: Llama 3, Scikit-learn (Cosine Similarity), Sentence-Transformers
- **Data & Scraping**: Crawl4AI, Playwright, Trakt API
- **Persistence**: Pandas, JSON-Schema

## 🚀 Getting Started

### Prerequisites

- Docker Desktop
- Trakt.tv API credentials (Client ID & Secret)

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/anshu2k24/filmish.git
cd filmish
```

2. **Configure Environment**

Create a `.env` file in the root directory:

```env
ClientID=your_id
ClientSecret=your_secret
```

3. **Spin up the Workspace**

```bash
docker-compose up -d
```

Access your AI lab at `http://localhost:8888` (Token: `rockey`).

## 📂 Project Structure

```
├── .env                # API Keys (Protected)
├── docker-compose.yml  # Orchestration for AI Lab
├── data/               # Persistent storage for history & vibe vectors
├── frontend/           # frontend for the solution
├── ai-workspace/          # Step-by-step pipeline execution
│   ├── my_data_extract.ipynb     # Trakt API & Data saving in csv for my Trakt data
│   ├── history_data     # My Trakt data in csv format
└── README.md
```

## 📈 Roadmap

- [x] Phase 1: Dockerized Research Environment, Trakt API Bridge & storing my history Trakt data in a csv
- [ ] Phase 2: Semantic Scraper implementation (Crawl4AI)
- [ ] Phase 3: Llama 3 Vibe-Vector generation
- [ ] Phase 4: Collaborative/Content Hybrid Recommendation Engine
- [ ] Phase 5: Deployment via Next.js Dashboard

## 🤝 Contributing

Contributions are welcome! If you have ideas for improving the recommendation algorithms or the scraping logic, please open an issue or submit a Pull Request.

# ❤️anshu2k24 -- UnderDev
