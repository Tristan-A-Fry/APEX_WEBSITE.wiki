---
~
---
### Header 

- Test 
- *Test 2*
- **Test 3**


```
        [HttpGet("summary")]
        public async Task<IActionResult> GetInventorySummary()
        {
            var inventoryItems = await _context.InventoryItems
                .Select(i => new
                {
                    i.Id,
                    i.Name,
                    i.Quantity,
                    i.Unit,
                    i.Barcode,
                    i.CreatedAt,
                    ClientName = i.Client.Name,
                    LocationName = i.Location.Name,
                    StatusName = i.InventoryStatus.Label,
                    CategoryName = i.InventoryCategory.Name
                })
                .OrderByDescending(i => i.CreatedAt)
                .ToListAsync();

            return Ok(inventoryItems);
        }
```


