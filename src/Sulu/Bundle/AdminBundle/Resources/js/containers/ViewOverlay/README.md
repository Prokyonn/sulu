This component opens a registered view in an [`Overlay`](#overlay). The view gets its own [`Router`](#router), which
does not touch the URL of the page, and its own [`Toolbar`](#toolbar). It is used by the
[`ViewOverlayList`](#viewoverlaylist) view.

> **_NOTE:_** This container is experimental, can be changed in the future and is not covered by our BC promise.

The view is opened by its name with the given attributes, so the parent views, e.g. tabs, are rendered around it as
usual.

* Closing asks the view first, as leaving a page does, so a changed form shows its leave dialog.
* A navigation which leaves the view of the page, e.g. with the back button of the browser, asks the view as well.
* A navigation to the `backView` of the view, e.g. after deleting, closes the overlay.
* Errors and warnings of the view are shown below the toolbar.
* The toolbar has no back button, and there is no [`Sidebar`](#sidebar), so a preview is not available.

| Prop           | Description                                                                       |
|----------------|-----------------------------------------------------------------------------------|
| `route`        | Name of the view that is opened in the overlay.                                   |
| `attributes`   | Attributes the view is opened with, e.g. `id` and `locale`.                       |
| `parentRouter` | The `Router` of the page the overlay is part of.                                  |
| `onClose`      | Called when the overlay should be removed. Render the component only while open.  |
| `title`        | Accessible name of the overlay, it is not visible.                                |
| `size`         | Optional, `small` or `large`. Without it the width follows the content.           |

The `route` and the `attributes` are only read when the component is mounted, pass another `key` to open something
else. A localized view needs the `locale` in the `attributes`.

```javascript static
{openedId &&
    <ViewOverlay
        attributes={{id: openedId, locale: 'en'}}
        onClose={handleClose}
        parentRouter={router}
        route="app.event_edit_form"
        size="large"
        title="Edit event"
    />
}
```
