## Customizer

All customizer setting need to be using `refresh` transport method and not using `postMessage` in the framework for faster development and consistent user experience (unless it is necessary to use `postMessage` method). Theme can override this behavior when needed for better user experience, but the framework should use `refresh` as default whenever possible.

## Folder Structure

If a feature require more than one file (including assets files), it should have a dedicated folder.

## Action and Filter Hooks

If possible, do not add any action and filter hooks except it's necessary. All function need to be static and not extendable.

## Admin Scripts

If possible do not use additional assets files such as JS and CSS. It's recommended to print script directly via (admin) head or (admin) footer hook.

## Enqueue Scripts

It is preferable to register the scripts globally and enqueue it locally.