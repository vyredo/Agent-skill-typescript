# Rule: DB Query Review Guidelines

N+1 query detection, indexing best practices, transaction management, migration safety, and ORM/SQL pitfalls.

## When to Apply

- When reviewing database queries
- When optimizing query performance
- When implementing new DB features
- When creating database migrations
- When debugging query-related issues

## N+1 Query Detection

### Problem

Querying a parent record and then fetching child records with separate queries:

```javascript
// N+1 problem
const users = await User.findAll();
for (const user of users) {
  const orders = await user.getOrders(); // Executes N+1 queries
}
```

### Solution

Use eager loading:

```javascript
// Eager loading (single query with join)
const users = await User.findAll({
  include: [{ model: Order }],
});
```

## Indexing Best Practices

### When to Index

- Columns used in WHERE clauses
- Columns used in JOIN conditions
- Columns used in ORDER BY or GROUP BY

### Index Types

- **Single Column**: `CREATE INDEX idx_users_email ON users(email);`
- **Composite**: `CREATE INDEX idx_users_name_age ON users(name, age);`
- **Unique**: `CREATE UNIQUE INDEX idx_users_email ON users(email);`
- **Partial**: `CREATE INDEX idx_active_users ON users(email) WHERE active = true;`

### Avoid Over-Indexing

- Each index increases write operations overhead
- Index only columns that are frequently queried
- Regularly review unused indexes

## Transaction Management

### ACID Properties

- **Atomicity**: All operations succeed or fail together
- **Consistency**: Database remains in valid state
- **Isolation**: Transactions don't interfere with each other
- **Durability**: Committed changes are permanent

### Transaction Example

```javascript
await sequelize.transaction(async t => {
  const user = await User.create({ name: 'John' }, { transaction: t });
  await Order.create({ userId: user.id, total: 100 }, { transaction: t });
  // Commit happens automatically if no errors
});
```

## Migration Safety

### Best Practices

- Keep migrations small and focused
- Test migrations in staging before production
- Back up data before running migrations
- Implement idempotent migrations if possible
- Add rollback scripts for critical changes

### Example Migration

```javascript
// 20240101000000-add-user-status.js
module.exports = {
  up: async (queryInterface, Sequelize) => {
    await queryInterface.addColumn('Users', 'status', {
      type: Sequelize.STRING,
      defaultValue: 'active',
    });
  },
  down: async queryInterface => {
    await queryInterface.removeColumn('Users', 'status');
  },
};
```

## ORM/SQL Pitfalls

### Lazy Loading

- Disabled by default in most ORMs
- Can cause N+1 queries if not configured properly

### SQL Injection

- Always use parameterized queries
- Never concatenate user input into SQL strings

### Large Result Sets

- Use pagination to limit result sizes
- Avoid SELECT \* queries

## Output Format

When reviewing database queries, check for N+1 issues, indexing, transaction management, and migration safety. Provide
recommendations for optimization and best practices.
