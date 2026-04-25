# Toko Elektronik Backend API

Backend API untuk sistem toko elektronik dengan fitur CRUD produk, pencarian, filter harga/stok, dan export PDF.

## Prerequisites

- Node.js (v14+)
- PostgreSQL (v12+)

## Installation

1. Masuk ke folder backend:
```bash
cd back-end
npm install
```

2. Buat file `.env` berdasarkan `.env.example`:
```bash
cp .env.example .env
```

3. Update `.env` dengan konfigurasi database PostgreSQL Anda:
```
PORT=5000
DB_USER=postgres
DB_PASSWORD=your_password
DB_HOST=localhost
DB_PORT=5432
DB_NAME=toko_elektronik
NODE_ENV=development
```

4. Jalankan migrations untuk membuat table:
```bash
npm run migrate
```

5. Start server:
```bash
npm start
```

Atau untuk development dengan auto-reload:
```bash
npm run dev
```

Server akan berjalan di `http://localhost:5000`

## Database Schema

### Table: products

```sql
CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  nama_produk VARCHAR(255) NOT NULL,
  deskripsi_produk TEXT,
  harga DECIMAL(10, 2) NOT NULL,
  stok INTEGER NOT NULL DEFAULT 0,
  tgl_dibuat TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  tgl_diperbarui TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## API Endpoints

### Health Check
- **GET** `/api/health` - Status server

### Products

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/products` | Get all products (dengan search, filter, pagination) |
| GET | `/api/products/:id` | Get product by ID |
| POST | `/api/products` | Create new product |
| PUT | `/api/products/:id` | Update product |
| DELETE | `/api/products/:id` | Delete product |
| GET | `/api/products/low-stock?threshold=5` | Get low stock products |
| GET | `/api/products/export/pdf` | Export products to PDF |

### Query Parameters (GET /api/products)
- `search` - Search by name or description
- `minPrice` - Minimum price filter
- `maxPrice` - Maximum price filter
- `page` - Page number (default: 1)
- `limit` - Items per page (default: 10)

**Example:**
```
GET /api/products?search=laptop&minPrice=5000000&maxPrice=15000000&page=1&limit=10
```

### Request Body (POST/PUT)

```json
{
  "nama_produk": "Laptop Gaming",
  "deskripsi_produk": "Gaming laptop dengan GPU RTX",
  "harga": 10000000,
  "stok": 5
}
```

### Response Format

#### Success Response
```json
{
  "success": true,
  "data": {
    "id": 1,
    "nama_produk": "Laptop Gaming",
    "deskripsi_produk": "Gaming laptop dengan GPU RTX",
    "harga": 10000000,
    "stok": 5,
    "tgl_dibuat": "2024-01-15T10:30:00Z",
    "tgl_diperbarui": "2024-01-20T14:20:00Z"
  }
}
```

#### Error Response
```json
{
  "success": false,
  "error": "Error message"
}
```

## Dependencies

- **express** - Web framework
- **pg** - PostgreSQL client
- **dotenv** - Environment variables
- **cors** - CORS middleware
- **joi** - Data validation
- **pdfkit** - PDF generation
- **nodemon** (dev) - Auto-reload server

## Project Structure

```
src/
├── config/database.js          # Database connection
├── models/Product.js           # Database queries
├── controllers/productController.js # Business logic
├── routes/productRoutes.js     # API routes
├── middleware/
│   ├── validation.js           # Input validation
│   └── errorHandler.js         # Error handling
├── database/migrate.js         # Migrations
├── utils/pdfGenerator.js       # PDF generation
└── server.js                   # Express app
```

## Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Setup .env file
cp .env.example .env
# Edit .env dengan database credentials

# 3. Create tables
npm run migrate

# 4. Start server
npm run dev
```

## Testing API

### Using cURL

Create product:
```bash
curl -X POST http://localhost:5000/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "nama_produk": "Smartphone",
    "deskripsi_produk": "Smartphone flagship",
    "harga": 12000000,
    "stok": 15
  }'
```

Get all products:
```bash
curl "http://localhost:5000/api/products?page=1&limit=10"
```

### Using Postman

Import `postman_collection.json` to Postman for pre-configured requests.

## License

ISC
# philips
