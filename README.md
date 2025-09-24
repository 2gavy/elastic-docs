# Calculate Daily Ingest from Elasticsearch

### Self-Managed v6.0 and above

#### Option 1 (Elasticsearch integration)

1. Install Elasticsearch integration
2. Go to [Elasticsearch] Indices & data streams usage (Technical Preview/Beta)

![Elasticsearch integration](/elasticsearch-dashboard.png)

#### Option 2 (Manual using Dev Tools)
1. Run the following query in Dev Tools:
```
GET /_cat/indices?v&h=index,store.size&bytes=gb
```
2. Sum all store.size values for the current time. Repeat after 24 hours.
3. The difference is the daily ingest.

### Serverless

#### Search AI Lake
1. Navigate to your Serverless project, View in AutoOps

![Search AI Lake](/serverless-autoops.png)