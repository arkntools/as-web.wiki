The repository feature allows as-web to browse a series of Asset Bundles online.

## Usage

Before using this feature, you must first install a userscript, as this functionality requires cross-origin requests.

<img width="220" height="242" alt="image" src="https://github.com/user-attachments/assets/b3d67d95-2999-4692-9aa6-eef1bc1e22fc" />

After installation, simply refresh the page.

Taking "Arknights" as an example, users can add `@arkntools/as-web-repo-arknights`.

<img width="526" height="302" alt="image" src="https://github.com/user-attachments/assets/af2cb829-9f4e-4b74-b2e8-dbf758650a11" />

Currently, I have only created this one repository. Maybe anyone will create repositories for other games in the future.

## Available Repositories

If you've created a resource repository for a game in this project, feel free to open an issue to let me know! I'll add it to the list.

| Name      | URL or NPM                         | Homepage                                                                                 |
| --------- | ---------------------------------- | ---------------------------------------------------------------------------------------- |
| Arknights | `@arkntools/as-web-repo-arknights` | [Link](https://github.com/arkntools/packages/tree/master/packages/as-web-repo-arknights) |

## Development

For development, please refer to:

- [@arkntools/as-web-repo](https://github.com/arkntools/packages/tree/master/packages/as-web-repo)
- [@arkntools/as-web-repo-arknights](https://github.com/arkntools/packages/tree/master/packages/as-web-repo-arknights)

Simply put, you just need to implement a series of interfaces as defined in `@arkntools/as-web-repo`.

`@arkntools/as-web-repo` provides a `request()` method, which is equivalent to the userscript's `GM_xmlhttpRequest()`. Please use it for cross-origin requests.

After completion, bundle the code into a single JS ESM module file and publish it to NPM or any accessible URL, then it can be added and used.

## Other details

Asset Bundle list and files are cached to IndexedDB, and cached data will be used directly when no version updates are detected.