# ServiceNow Solutions

Open-source utilities and tools for the ServiceNow platform. Each solution is self-contained in its own folder with documentation and source files.

## Solutions

| Solution | Type | Description |
|----------|------|-------------|
| [RefFieldFetcher](./RefFieldFetcher/) | Script Include | Generic async GlideAjax endpoint — one Script Include to replace all your synchronous reference lookups |
| [CategoryChoiceManager](./CategoryChoiceManager/) | Service Portal Widget | Bulk-create incident categories, subcategories, and close codes with live preview and progress tracking |

## Installation

Each solution folder has its own README with specific installation steps. General approaches:

**Update Set XML** (RefFieldFetcher):
1. Download the XML from the solution folder
2. Navigate to **Retrieved Update Sets > Import Update Set from XML**
3. Upload, **Preview**, then **Commit**

**Widget** (CategoryChoiceManager):
1. Go to **Service Portal > Widgets > New**
2. Copy each file into the corresponding widget field (server script, client controller, HTML, CSS)
3. Add the widget to a portal page

## Contributing

Have a ServiceNow utility that could help the community? Open an issue or PR.

## License

MIT License — see [LICENSE](./LICENSE) for details.
