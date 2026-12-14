# EF1003 source evidence (for reviewer verification)

Code commit `dc3319edeae8ee606082e0044d0a70c80eecc1a0`. Build warnings EF1003 were reported at the two sites below (engineer build log, 14 Dec 2026). Exact source follows; the reviewer should verify that the only concatenated value is the EF-model table name and that `lockedSaleItemIds` / `tenantId` are passed as `{0}`/`{1}` parameters.

## backend/BoutiquePOS.Application/Features/Returns/ProcessReturn/ProcessReturn_Handler.cs lines 166–185

```csharp
   166	        // to prevent double-refunds, not to avoid deadlocks.
   167	        var lockedSaleItemIds = request.Items.Select(i => i.SaleItemId).Distinct().ToList();
   168	        // Resolve the physical table name from the EF model rather than hardcoding
   169	        // "SaleItems". The project's snake_case naming convention maps SaleItem
   170	        // to sale_items, and a hardcoded name would silently break on any future
   171	        // schema rename.
   172	        var saleItemsTable = _context.Model
   173	            .FindEntityType(typeof(BoutiquePOS.Domain.Entities.Billing.SaleItem))!
   174	            .GetTableName()!;
   175	        // C4 Phase B - PRIMARY double-refund defense (ADR 002 section 5.5).
   176	        // Table name is concatenated from EF model metadata (not user input);
   177	        // {0}/{1} are value parameters for lockedSaleItemIds and tenantId.
   178	        // IgnoreQueryFilters() prevents EF from wrapping the FOR UPDATE in a
   179	        // subquery, which Postgres rejects; tenancy is enforced by TenantId.
   180	        await _context.SaleItems
   181	            .FromSqlRaw(
   182	                "SELECT * FROM \"" + saleItemsTable + "\" WHERE \"Id\" = ANY({0}) AND \"TenantId\" = {1} FOR UPDATE",
   183	                lockedSaleItemIds, tenantId)
   184	            .IgnoreQueryFilters()
   185	            .ToListAsync(cancellationToken);
```

## backend/BoutiquePOS.Application/Features/Returns/ProcessExchange/ProcessExchange_Handler.cs lines 270–282

```csharp
   270	        //    identical to ProcessReturn_Handler's steps 1b-4.
   271	        var lockedSaleItemIds = request.ReturnItems.Select(i => i.SaleItemId).Distinct().ToList();
   272	        var saleItemsTable = _context.Model
   273	            .FindEntityType(typeof(BoutiquePOS.Domain.Entities.Billing.SaleItem))!
   274	            .GetTableName()!;
   275	        await _context.SaleItems
   276	            .FromSqlRaw(
   277	                "SELECT * FROM \"" + saleItemsTable + "\" WHERE \"Id\" = ANY({0}) AND \"TenantId\" = {1} FOR UPDATE",
   278	                lockedSaleItemIds, tenantId)
   279	            .IgnoreQueryFilters()
   280	            .ToListAsync(cancellationToken);
   281	
   282	        var quoteResult = await ReturnQuoteBuilder.BuildAsync(
```

Developer assessment: false positive (table name from `_context.Model.FindEntityType(typeof(SaleItem)).GetTableName()`, not user input). Status: **pending reviewer source verification**.
