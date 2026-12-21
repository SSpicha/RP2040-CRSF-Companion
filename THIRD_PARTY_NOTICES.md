# Third-party notices

The original code in this repository is licensed under the [MIT License](LICENSE).
Third-party components keep their own licenses:

| Component | Version | License | Role |
| --- | --- | --- | --- |
| [React / ReactDOM](https://github.com/facebook/react) | 18.3.1 | MIT | UI runtime (bundled into `dist/index.html` / `companion-app.html`) |
| [Vite](https://github.com/vitejs/vite) | 8.4.4 | MIT | Build tooling (helper code may be bundled) |
| [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react) | 6.3.1 | MIT | Build plugin |
| [vite-plugin-singlefile](https://github.com/richardtallent/vite-plugin-singlefile) | 2.3.4 | MIT | Build plugin (inlines JS/CSS into one HTML file) |
| [TypeScript](https://github.com/microsoft/TypeScript) | 5.9.3 | Apache-2.0 | Build tooling |
| [@types/react](https://github.com/DefinitelyTyped/DefinitelyTyped) | 18.3.33 | MIT | Development type definitions |
| [@types/react-dom](https://github.com/DefinitelyTyped/DefinitelyTyped) | 18.3.7 | MIT | Development type definitions |

Exact versions, transitive dependencies and their license metadata are pinned
in `package-lock.json`. License texts are available in the respective upstream
packages.

Third-party notices for the firmware repositories (`RP2040-CRSF-to-USB-Gamepad`
and `RP2040-CRSF-Gamepad-RS`) are kept in those repositories.
