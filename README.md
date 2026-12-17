# Mini ERP — Inventory & Purchase Order Management

A Laravel-based Mini ERP application for managing suppliers, products, inventory, purchase orders, stock receiving, and supplier expenditure reporting.

The application includes a Blade web interface and REST API endpoints secured with Laravel Sanctum.

## Features

### Supplier and product management
- Manage supplier records.
- Maintain a product catalogue.
- Track available stock.
- Monitor low-stock items.

### Purchase order workflow
- Create and manage purchase orders.
- Track purchase order status through the lifecycle:

  ```text
  DRAFT → APPROVED → RECEIVED
  ```

- Calculate purchase order subtotals and totals.
- Update inventory when an order is received.

### Dashboard and reporting
- Inventory and expenditure statistics.
- Supplier expenditure report.
- Low-stock monitoring.

### Backend and data integrity
- REST API authentication with Laravel Sanctum.
- Database transactions for critical operations.
- Row locking during stock updates.
- Eager loading to avoid N+1 query patterns.
- Database indexes for frequently queried data.
- Automated PHPUnit tests.

## Technology Stack

- **Backend:** PHP, Laravel
- **Frontend:** Blade
- **API authentication:** Laravel Sanctum
- **Database:** Relational database configured through Laravel
- **Testing:** PHPUnit

## Requirements

- PHP version compatible with the Laravel version in `composer.json`
- Composer
- A database supported by Laravel

## Local Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/avinash529/mini-erp.git
   cd mini-erp
   ```

2. Install dependencies:

   ```bash
   composer install
   ```

3. Create the environment file and generate the application key:

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. Configure your database connection in `.env`.

5. Run migrations:

   ```bash
   php artisan migrate
   ```

6. Start the development server:

   ```bash
   php artisan serve
   ```

## Running Tests

Run the test suite:

```bash
php artisan test
```

## Engineering Focus

This project demonstrates common ERP workflows and backend practices, including inventory consistency, purchase order state transitions, transaction handling, row-level locking, API authentication, and automated testing.

## Author

**Avinash R**

- Portfolio: https://avinashr-portfolio.vercel.app
- GitHub: https://github.com/avinash529
