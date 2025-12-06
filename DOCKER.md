# Docker Development Environment

## Quick Start with Docker Compose

The easiest way to run this project with Docker is using Docker Compose:

```powershell
# Start all services (PostgreSQL + Redis + Rails app)
docker-compose up

# Or run in detached mode
docker-compose up -d

# View logs
docker-compose logs -f web

# Stop all services
docker-compose down

# Stop and remove volumes (clean slate)
docker-compose down -v
```

The app will be available at http://localhost:3000

## Building the Production Image

If you need to build the production Docker image:

```powershell
# Build the image
docker build -t soundcloud:latest .

# Run with external PostgreSQL
docker run -p 3000:3000 `
  -e RAILS_ENV=production `
  -e DATABASE_URL="postgres://user:pass@host:5432/soundcloud_production" `
  -e RAILS_MASTER_KEY="your-master-key-here" `
  -e SECRET_KEY_BASE="your-secret-key-base" `
  soundcloud:latest
```

## Environment Variables

- `DATABASE_URL` - PostgreSQL connection string
- `REDIS_URL` - Redis connection string (default: redis://localhost:6379/0)
- `RAILS_MASTER_KEY` - Rails credentials master key
- `SECRET_KEY_BASE` - Rails secret key for production

## Troubleshooting

### Network Issues
If you get "no such host" errors when building:
1. Check Docker Desktop is running
2. Check your internet connection
3. If behind a corporate proxy, configure Docker Desktop proxy settings

### Build Fails
```powershell
# Clean Docker cache and rebuild
docker-compose down -v
docker system prune -a
docker-compose build --no-cache
docker-compose up
```

### Database Issues
```powershell
# Reset the database
docker-compose exec web bin/rails db:reset

# Run migrations
docker-compose exec web bin/rails db:migrate
```

## Development Without Docker

If Docker isn't working, run locally:

```powershell
# Install dependencies
bundle install

# Setup database (requires PostgreSQL running locally)
bin/setup

# Start the dev server
bin/dev
```

See main README for Ruby and PostgreSQL installation instructions.
