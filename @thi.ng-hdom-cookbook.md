## About

This page describes some re-usable [@thi.ng/hdom](https://github.com/thi-ng/umbrella/tree/master/packages/hdom) components and patterns of working with such components in general. Some of these might be refactored and integrated into the [@thi.ng/hdom-components](https://github.com/thi-ng/umbrella/tree/master/packages/hdom-components) package in the future.

Unless otherwise stated, all following recipes are utilizing the base project structure & types defined by the [create-hdom-app](https://github.com/thi-ng/create-hdom-app) project generator. Please see detailed comments in the generated source code to learn more about the structure and role of the types used here.

In short, `AppContext` is an object automatically passed to all component functions embedded in an hdom tree. The project generator defines a minimal version as shown below, but it's free extensible by the user:

```ts
interface AppContext {
    bus: EventBus;
    ui: UIAttribs;
    views: AppViews;
}
```

`AppViews` serves as pre-declaration of derived views of certain values in the central app state atom. It too is freely editable. The views are actually defined in the generated `src/config.ts` file and instantiated automatically when the app starts.

```ts
interface AppViews extends Record<keyof AppViews, IView<any>> {
    route: IView<RouteMatch>;
    routeComponent: IView<any>;
    ...
}
```

Lastly `UIAttribs` is a pre-definition of UI styling attributes and used to a) provide a single source of truth for styling info and b) ensure component functions refer to known style keys. The structure of `UIAttribs` is completely free. `create-hdom-app` utilizes the [Tachyons](http://tachyons.io/) CSS library, since it's IMHO perfectly suited, but it's no hard requirement, just a recommendation.

A concrete implementation might look like:
```ts
interface UIAttribs {
   root: any;
   label: any;
   input: any;
   ...
}

const ui: UIAttribs = {
    root: { class: "w-100 vh-100 overflow-hidden flex" },
    label: { class: "w5" },
    input: { class: "w5 ttu bg-transparent" }
    ...
};
```

## Cancellable text input

This higher-order textfield component sources its value from a preconfigured app state view and triggers an event to store value changes. Each time the input element is being focused we record the current value, which is then being restored if the user types `Esc` and thereby cancels any edits made. Pressing `Enter` triggers `element.blur()`.

```ts
export function cancelableInput(ctx: AppContext, view: IView<string | number>, eventID: string) {
    let prev: string;
    attribs = {
        ...ctx.ui.input,
        type: "text",
        onfocus: (e) => (prev = view.deref()),
        oninput: (e) => ctx.bus.dispatch([eventID, e.target.value]),
        onkeydown: (e: KeyboardEvent) => {
            switch (e.key) {
                case "Escape":
                    ctx.bus.dispatch([eventID, prev]);
                    (<HTMLElement>e.target).blur();
                    break;
                case "Enter":
                    ctx.bus.dispatch([eventID, (<HTMLInputElement>e.target).value]);
                    (<HTMLInputElement>e.target).blur();
                    break;
                default:
            }
        }
    };
    return () => ["input", {...attribs, value: view.deref()}];
}
```

### Usage example

```ts
function labeledInput(ctx: AppContext, view: IView<string | number>, label: string) {
    const name = cancelableInput(ctx, ctx.views.name, "set-name");
    return () => ["div", ["label", ctx.ui.label, label], name];
}

function demoForm(ctx: AppContext) {
    const firstName = labeledInput(ctx, ctx.views.firstName, "First name");
    const surname = labeledInput(ctx, ctx.views.surname, "Surname");
    return () => ["div", firstName, surname];
}
```