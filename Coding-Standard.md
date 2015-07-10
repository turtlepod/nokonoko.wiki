## Customizer

All customizer setting need to be using `refresh` transport method and not using `postMessage` in the framework for faster development and consistent user experience unless it is necessary. Theme can override this behavior when needed for better user experience, but the framework should use `refresh` as default whenever possible.