# Inventory Sales Management Database
Oracle SQL relational database for multi-store inventory, sales, and business analytics

**Project Overview**
A relational database management system developed using Oracle SQL to support inventory tracking, sales management, and business operations across multiple retail locations.

**Technologies Used**
- Oracle SQL
- Oracle Database
- SQL Developer

**Database Design**
The database consists of 9 interconnected tables:
1. STORES serve as the central hub of all retail operations. Each store represents a physical location with complete address details, contact information, and operational metadata.
2. EMPLOYEES represent the staff members across all stores, capturing their personal information, position, compensation structure, and store assignment.
3. CATEGORIES organize products into a hierarchical taxonomy, supporting both main categories and subcategories.
4. SUPPLIERS track the vendors and manufacturers who provide products to the retail chain.
5. CUSTOMERS maintain comprehensive profiles of all individuals and organizations that purchase from the retail chain.
6. PRODUCTS represent the master catalog of all items available for sale, including pricing, sourcing, and inventory control parameters.
7. ORDERS capture complete transaction details, representing the header-level information for each customer purchase.
8. ORDER_ITEMS represent individual line items within orders, capturing the specific products purchased, quantities, and pricing.
9. INVENTORY tracks real-time stock levels for each product at each store location, enabling multi-location inventory management.

**Key Features**
- Normalized Relational Database Design: Structured nine interconnected tables with normalized data relationships.
- Data Integrity: Implemented primary and foreign keys, check and unique constraints, enum fields, generated columns, and normalization.
- Automated Updates: Created database triggers to automatically update modification timestamps.
- Performance Optimization: Added indexes to improve query performance across frequently accessed fields. Strategic denormalization is also utilized for performance optimization, such as in some of the generated columns to improve query performance. 
- Inventory Management: Tracks stock levels, allocated quantities, available inventory, and reorder thresholds.
- Sample Data: Populated the database with sample retail operations across three store locations.

**Business Intelligence & Analytical Queries**
1. Multi-Store Performance: Evaluates store revenue, order volume, average order value, and customer activity.
2. Employee Sales Performance: Analyzes employee sales, commissions, and customer activity.
3. Inventory Optimization: Identifies low-stock products, available inventory, and product sales trends.
4. Customer Retention Analysis: Evaluates customer lifetime value, purchasing activity, and retention segments.
5. Product Profitability: Examines product margins, inventory levels, sales volume, and generated profit.

**Running the Project**
1. Connect to an Oracle Database instance using Oracle SQL Developer.
2. Execute the database creation scripts in the appropriate order.
3. Insert the provided sample data.
4. Run the analytical queries to explore sales, inventory, and customer performance.
5. Execute the verification queries to validate database creation and sample records.
Note: This project uses synthetic sample data for demonstration purposes.

**Project Objectives**
- Apply relational database design and normalization principles.
- Develop complex SQL queries using joins, aggregations, subqueries, and conditional logic.
- Implement database constraints and automated processes.
- Extract business insights from structured sales and inventory data.

