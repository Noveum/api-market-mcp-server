# API-MARKET MCP Server

## Hosted OAuth gateway (recommended)

[Connect API.market to your AI app](https://api.market/mcp) through the hosted Streamable HTTP endpoint:

```text
https://api.market/api/mcp/gateway
```

The hosted gateway supports OAuth (recommended) or an API key. It lets agents discover and call APIs for image and video generation, web search, maps, data, and more. The [setup page](https://api.market/mcp) shows the current catalog size. Free tiers and paid plans vary by API, and connecting with OAuth does not remove subscriptions or usage charges.

### OAuth setup

- **Claude:** in Claude web or Desktop, open **Customize → Connectors → + → Add custom connector** and paste the endpoint above. Use automatic OAuth and leave optional client credentials blank. Team and Enterprise owners add it first under **Organization settings → Connectors → Add → Custom → Web**. See [Claude's custom connector guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).
- **Codex:** run `codex mcp add api-market --url https://api.market/api/mcp/gateway`, then `codex mcp login api-market`.
- **Claude Code:** run `claude mcp add --transport http api-market https://api.market/api/mcp/gateway`, then authenticate through `/mcp`.
- **Cursor:** merge the configuration below into `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project), keeping other servers. Then open **Customize → MCPs** (**MCP settings** in older versions) and authenticate `api-market`. See [Cursor's MCP docs](https://cursor.com/docs/mcp).

```json
{
  "mcpServers": {
    "api-market": {
      "url": "https://api.market/api/mcp/gateway"
    }
  }
}
```

See the [current setup guide](https://api.market/mcp) for ChatGPT, VS Code, API-key setup, and client-specific account requirements. Review requested permissions and tool actions; access can be revoked in [Connected Apps](https://api.market/account/connected-apps).

### About the code in this repository

This repository contains the earlier **local npm implementation**, not the source code of the hosted gateway. The local installation and development instructions below remain available for that implementation. Hosted gateway and local package versions are separate.

---

## About the local implementation
A Model Context Protocol (MCP) server that exposes API-Market's endpoints as MCP resources. This server allows Large Language Models to discover and interact with APIs defined by OpenAPI specifications through the MCP protocol.  
By default it loads only the OpenAPI specs listed in `modified_files.txt`, a small fixed subset of the [API.market](https://api.market/) catalog shown under [List of APIs in this MCP](#list-of-apis-in-this-mcp). Pass `--openapi-spec` or set `OPENAPI_SPEC_PATH` to load a different list of spec files. Use the hosted gateway above to reach the full catalog. Each API keeps its own free tier or paid plan.

## Quick Start

You do not need to clone this repository to use this MCP server. You can simply configure it in your client of choice.

### For Claude Desktop
1. Locate or create your Claude Desktop configuration file:
   - On macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
2. Add the following configuration to enable the API-Market MCP server:
   ```json
   {
     "mcpServers": {
       "api-market": {
         "command": "npx",
         "args": ["-y", "@noveum-ai/mcp-server"],
         "env": {
           "API_HEADERS": "x-magicapi-key:your-api-key"
         }
       }
     }
   }
   ```
### For Cursor
1. Go to File -> Preferences -> Cursor Settings.
2. Select MCP.
3. Click on Add new global MCP Server.
4. Paste the following into the mcp.json file.

```json
  {
    "mcpServers": {
      "api-market": {
        "command": "npx",
        "args": [
          "-y",
          "@noveum-ai/mcp-server",
          "--headers",
          "x-magicapi-key:<your-api-key>"
        ]
      }
    }
  }
```
Alternatively, add this as the first entry in mcpServers.
```json  
    "api-market": {
      "command": "npx",
      "args": [
        "-y",
        "@noveum-ai/mcp-server",
        "--headers",
        "x-magicapi-key:<your-api-key>"
      ]
    },
```
5. For older versions of Cursor, add the following command after clicking on Add new MCP server 
```bash
npx -y @noveum-ai/mcp-server --headers x-magicapi-key:your-api-key
```
## Getting an API Key from API.market

 To obtain an API key
 1. Log in to [API.market](https://api.market/)
 2. Go to your profile and select 'My API Keys'
 3. Your API keys will be displayed here

## List of APIs in this MCP

- [GET-trueway-matrix-MatrixService-CalculateDrivingMatrix](https://api.market/store/trueway/matrix)
- [GET-magicapi-whisper-predictions--request_id](https://api.market/store/magicapi/whisper)
- [POST-magicapi-whisper-whisper](https://api.market/store/magicapi/whisper)
- [POST-capix-faceswap-upload](https://api.market/store/capix/faceswap)
- [POST-capix-faceswap-faceswap-v1-image](https://api.market/store/capix/faceswap)
- [POST-capix-faceswap-faceswap-v1-video](https://api.market/store/capix/faceswap)
- [POST-capix-faceswap-result](https://api.market/store/capix/faceswap)
- [GET-trueway-geocoding-GeocodingService-Geocode](https://api.market/store/trueway/geocoding)
- [GET-trueway-geocoding-GeocodingService-ReverseGeocode](https://api.market/store/trueway/geocoding)
- [POST-magicapi-dnschecker-dnschecker](https://api.market/store/magicapi/dnschecker)
- [GET-magicapi-coder-predictions--request_id](https://api.market/store/magicapi/coder)
- [POST-magicapi-coder-coder](https://api.market/store/magicapi/coder)
- [POST-bridgeml-nsfw-detection-nsfw_detection](https://api.market/store/bridgeml/nsfw)
- [GET-magicapi-whois-whois--domain-](https://api.market/store/magicapi/whois)
- [GET-magicapi-deblurer-predictions--request_id](https://api.market/store/magicapi/deblurer)
- [POST-magicapi-deblurer-deblurer](https://api.market/store/magicapi/deblurer)
- [POST-bridgeml-text-to-image-text_to_image](https://api.market/store/bridgeml/text)
- [GET-magicapi-period-predictions--request_id](https://api.market/store/magicapi/period)
- [POST-magicapi-period-period](https://api.market/store/magicapi/period)
- [GET-trueway-places-PlacesService-FindPlaceByText](https://api.market/store/trueway/places)
- [GET-trueway-places-PlacesService-FindPlacesNearby](https://api.market/store/trueway/places)
- [GET-magicapi-hair-predictions--request_id](https://api.market/store/magicapi/hair)
- [POST-magicapi-hair-hair](https://api.market/store/magicapi/hair)
- [POST-bridgeml-codellama-bridgeml-codellama](https://api.market/store/bridgeml/codellama)
- [GET-brave-brave-videos-search](https://api.market/store/brave/brave)
- [GET-brave-brave-web-search](https://api.market/store/brave/brave)
- [GET-brave-brave-images-search](https://api.market/store/brave/brave)
- [GET-brave-brave-news-search](https://api.market/store/brave/brave)
- [GET-brave-brave-suggest-search](https://api.market/store/brave/brave)
- [GET-brave-brave-spellcheck-search](https://api.market/store/brave/brave)
- [POST-magicapi-domainchecker-check_domains](https://api.market/store/magicapi/domainchecker)
- [GET-trueway-routing-DirectionsService-FindDrivingRoute](https://api.market/store/trueway/routing)
- [GET-trueway-routing-DirectionsService-FindDrivingPath](https://api.market/store/trueway/routing)
- [POST-pipfeed-parse-extract](https://api.market/store/pipfeed/parse)

## Example and Usage
### Example 1
We can use the agent to find a route between any two points

![Example 1](./images/example1.png "Example 1")

### Example 2
We can use the agent to find news about any topic, and then dig deeper into the articles

![Example 2.1](./images/example2.1.png "Example 2.1")
![Example 2.2](./images/example2.2.png "Example 2.2")

### Example 3
We can use the agent to look for available domains

![Example 3](./images/example3.png "Example 3")

## Development

### Adding a New API to the MCP Server

The `utils` folder contains helper scripts for managing API configurations, parsing OpenAPI specifications, and registering new APIs into the MCP server.

#### 1. Locate the OpenAPI Specification
Find the OpenAPI JSON for the API you want to integrate. After that, create a folder `json_files` in the root directory of the project and add your OpenAPI JSON spec to the folder

#### 2. Modify the OpenAPI Specification
After obtaining the OpenAPI spec, use `modify_api.py` to update the path inside the spec to include the file name.

```bash
python utils/modify_api.py
```

#### 3. Update API Summaries
After modifying the paths, update the API summaries by choosing one of the following options:

- **Automatically shorten summaries using an LLM:**

```bash
python utils/LLM_summary_shortener.py 
```

- **Manually update the summaries:**

```bash
python utils/manual_summary_shortener.py 
```

#### 4. Build and Test

Rebuild the project to apply the changes:

```bash
npm run build
```

Then, test the new API integration using:

```bash
npm run inspect
```

#### 5. Submit Your Changes
If you want to contribute this new API to the repository:
- Fork the repo.
- Create a branch.
- Submit a pull request (PR).

#### 6. Publish the MCP server (Optional)
If you want to publish your changes:
- Update the `package.json` accordingly (e.g., update the version, name, etc.).
- Publish the package:
```bash
npm publish --access public
```

## Development Tools

### Building
- `npm run build` - Builds the TypeScript source.
- `npm run clean` - Removes build artifacts.
- `npm run typecheck` - Runs TypeScript type checking.

### Development Mode
- `npm run dev` - Watches source files and rebuilds on changes.
- `npm run inspect-watch` - Runs the inspector with auto-reload on changes.

### Code Quality
- `npm run lint` - Runs ESLint.
- `npm run typecheck` - Verifies TypeScript types.

<!-- ##### Set Environment Variables:
Configure your environment by running the following commands:
```bash
export OPENAPI_SPEC_PATH=modified_files.txt # optional
export API_BASE_URL=https://api.magicapi.dev/api/v1/ # optional
export API_HEADERS="x-magicapi-key:your-api-key"
``` -->

#### Command Line Arguments
```bash
npm run inspect -- \
  --api-base-url https://api.magicapi.dev/api/v1/ \
  --openapi-spec modified_files.txt \
  --headers "x-magicapi-key:your-api-key" \
  --name "my-mcp-server" \
  --version "1.0.0"
```

### Development Workflow
1. Start the development environment:
```bash
npm run inspect-watch
```
2. Modify the TypeScript files in `src/`.
3. The server will automatically rebuild and restart.
4. Use the MCP Inspector UI to test your changes.

### Debugging or Running Locally
To debug or run the MCP server locally:
1. Clone the repository and install dependencies:
```bash
git clone https://github.com/Noveum/api-market-mcp-server.git
cd api-market-mcp-server
npm install
```
2. Build the server:
```bash
npm run build
```
3. For debugging, you can run:
```bash
npm run inspect 
```

### Contributing
1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Run tests and linting:
```bash
npm run typecheck
npm run lint
```
5. Submit a pull request.

### License
MIT
