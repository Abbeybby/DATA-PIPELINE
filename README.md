. Batch Processing Pipeline

Batch processing involves collecting data and processing it together at scheduled intervals or when needed.

The batch pipeline follows three main stages:

Extract: Read raw order data from a CSV file.

Transform: Filter completed orders and calculate revenue, order count, and average order value by region.

Load: Save the processed results into a CSV file.

2. Streaming Processing Pipeline

Streaming processing handles data events individually as they arrive, rather than waiting to process a complete batch.

The streaming pipeline demonstrates the following stages:

Event Source: Read order events one at a time.

Validation: Check that required fields are available and that order values are valid.

Enrichment: Add a processing timestamp and classify orders into value tiers (low, mid, and high).

Output: Display the processed order information and track processed and skipped events.
