# Sardar - AI-Powered Fitness E-Commerce Platform 💪

An intelligent fitness e-commerce platform where your personal AI shopping assistant, **Sardar**, guides you through your fitness journey by recommending the perfect equipment, supplements, and wearables tailored to your goals.

## 🎯 Project Vision

Sardar transforms the traditional online shopping experience into a personalized fitness consultation. Whether you're a beginner looking to start your fitness journey or an experienced athlete seeking specific equipment, Sardar analyzes your goals, fitness level, and preferences to curate the perfect product selections.

## ✨ Key Features

### Current (Tier 1 - Foundation)
- **Specialized Fitness Catalog**: Curated products for serious fitness enthusiasts
  - Dumbbells & Weights
  - Resistance Bands & Cables
  - Yoga Mats & Accessories
  - Exercise Machines
  - Supplements (Protein, Pre-Workout, Vitamins)
  - Fitness Wearables (Trackers, BP Monitors, Smart Watches)
- **Smart Shopping Cart**: Seamless cart management with session persistence
- **Wishlist**: Save products for later
- **Modern UI**: Clean, responsive design optimized for mobile and desktop
- **Product Search & Filters**: Find exactly what you need quickly

### Coming Soon
- **Tier 2**: User authentication, profiles, and address management
- **Tier 3**: Payment integration (Razorpay), order tracking, invoices
- **Tier 4**: Admin dashboard, reviews & ratings, email notifications
- **Tier 5**: Docker, Redis caching, Celery task queues, CI/CD pipeline
- **Tier 6**: **Sardar AI Assistant** - The game changer!
  - 3D animated shopping assistant
  - Voice-enabled conversations (speak and listen)
  - Personalized fitness questionnaire
  - AI-powered product recommendations
  - Guided shopping experience
  - Fitness plan generation
- **Tier 7**: Deployment, PWA, mobile optimization

## 🏗️ Project Structure

```
sardar/
├── core/                 # Landing pages, base templates, authentication
├── item/                 # Product catalog, cart, wishlist functionality
├── conversation/         # Messaging system (for future customer support)
├── dashboard/            # User profiles and dashboards
├── sardar/              # Main project settings and configuration
├── static/              # Static files (CSS, JS, images)
├── media/               # User-uploaded content (product images)
├── manage.py            # Django management script
└── db.sqlite3           # Development database
```

## 🛠️ Tech Stack

### Current
- **Backend**: Django 5.2.9 + Python 3.10+
- **Frontend**: Django Templates + Tailwind CSS
- **Database**: SQLite (development) → PostgreSQL (production in Tier 5)
- **Styling**: Tailwind CSS for modern, responsive design

### Planned
- **AI**: OpenRouter API (Llama 3.1 / Mistral) with LangChain
- **Voice**: Web Speech API for TTS/STT
- **3D Avatar**: Ready Player Me or custom 3D model
- **Caching**: Redis
- **Task Queue**: Celery
- **Payments**: Razorpay (India-specific)
- **Deployment**: Railway / Render (free tier)

## 🚀 Quick Start

### Prerequisites
- Python 3.10 or higher
- Node.js 18+ (for Tailwind CSS)
- pip (Python package manager)
- Virtual environment (recommended)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/sharma-sugurthi/puddle.git sardar
   cd sardar
   ```

2. **Create and activate virtual environment**
   ```bash
   # On Linux/Mac
   python3 -m venv env
   source env/bin/activate
   
   # On Windows
   python -m venv env
   env\Scripts\activate
   ```

3. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Install Node.js dependencies (for Tailwind CSS)**
   ```bash
   npm install
   ```

5. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env and add your SECRET_KEY
   ```

6. **Run migrations**
   ```bash
   python manage.py migrate
   ```

7. **Create a superuser**
   ```bash
   python manage.py createsuperuser
   ```

8. **Seed the database with fitness products**
   ```bash
   python manage.py seed_products
   ```

9. **Build Tailwind CSS**
   ```bash
   npm run build:css
   ```
   
   For development with auto-rebuild:
   ```bash
   npm run watch:css
   ```

10. **Run the development server**
    ```bash
    python manage.py runserver
    ```

    The application will be available at `http://localhost:8000`

## 📝 Environment Variables

Create a `.env` file in the project root:

```env
# Django Configuration
SECRET_KEY=your-secret-key-here-change-in-production
DEBUG=True

# Database (optional - defaults to SQLite)
# DATABASE_URL=sqlite:///db.sqlite3

# Allowed Hosts (comma-separated)
ALLOWED_HOSTS=localhost,127.0.0.1

# Environment
ENVIRONMENT=development
```

## 🗄️ Database Models

### Product Catalog
- **Category**: Product categories with icons and descriptions
- **Product**: Enhanced model with fitness-specific attributes
  - Brand, SKU, stock quantity
  - Weight, dimensions, material
  - Size, color, flavor (for supplements)
  - Discount percentage, featured flag
- **ProductImage**: Multiple images per product
- **ProductReview**: Customer reviews and ratings (Tier 4)

### Shopping
- **Cart**: Shopping cart (user or session-based)
- **CartItem**: Items in cart with quantities
- **Wishlist**: Saved products for later

### Orders (Tier 3)
- Order management with status tracking
- Invoice generation

## 🔧 Common Commands

```bash
# Run development server
python manage.py runserver

# Create migrations
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser

# Seed products
python manage.py seed_products

# Built Tailwind CSS (production)
npm run build:css

# Watch Tailwind CSS (development)
npm run watch:css

# Access admin panel
# Visit http://localhost:8000/admin
```

## 🎨 Design Philosophy

Sardar embodies strength, trust, and guidance - just like its namesake. The platform features:

- **Bold, energetic design**: Vibrant colors that motivate
- **Clean, modern UI**: Distraction-free shopping experience
- **Mobile-first approach**: Perfect on any device
- **Fast performance**: Optimized for speed
- **Accessibility**: Everyone can use Sardar

## 🤝 Contributing

This project is actively being developed as a portfolio piece to showcase industry-grade development practices. While it's not open for contributions yet, feel free to:

1. ⭐ Star the repository
2. 🐛 Report bugs via Issues
3. 💡 Suggest features via Issues
4. 📖 Follow the development journey

## 📈 Development Roadmap

Check out our [task.md](/.gemini/antigravity/brain/cb478e6f-d4fa-4a98-93bb-3cbf4ab01508/task.md) for the complete development roadmap across all 7 tiers.

**Current Status**: 🏗️ Tier 1 - Building Foundation

## 📄 License

This project is open source and available under the MIT License.

## 👥 Author

- **Sugurthi Manisharma** - [GitHub Profile](https://github.com/sharma-sugurthi)

## 💡 Inspiration

Named after the "Iron Man of India" Sardar Vallabhbhai Patel, this platform embodies strength, guidance, and the spirit of helping others achieve their goals. Just as Sardar Patel united India, our Sardar AI assistant unites fitness enthusiasts with the perfect products for their journey.

---

**Built with 💪 for fitness enthusiasts, by fitness enthusiasts**

*Last Updated*: January 2026
# sardar_fitness_marketplace
