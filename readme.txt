1. clone repo
2. add to .env: 
- NOTION_TOKEN 
- AUTH_TOKEN
3. dev  => npm run dev -- --transport http --port 8002
4. prod => 
5. create a Bearer auth with the AUTH_TOKEN in n8n credentials, add that to the mcp client node with endpoint: "http://0.0.0.0:8002/mcp" and "HTTP streamable" as server transport.
- Might need to update n8n for "Server Transport" option in the mcp client node.

CURL Test:
curl -H "Authorization: Bearer abc" \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-d '{
    "jsonrpc": "2.0",
    "method": "initialize",
    "params": {
        "protocolVersion": "2024-05-01",
        "capabilities": {
            "sampling": {},
            "elicitation": {},
            "roots": { "listChanged": true }
        },
        "clientInfo": {
            "name": "my-app",
            "version": "1.0.0",
            "title": "My Application"
        }
    }
}' \
http://0.0.0.0:3000/mcp