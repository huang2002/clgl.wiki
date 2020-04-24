# Root

```ts
/**
 * The type of output buffer
 * (two-dimension arrays)
 */type OutputBuffer = (string | null | undefined)[][];
type RootOptions = Partial<{
    width: number;
    height: number;
    childNodes: Node[];
    background: string;
}>;

/**
 * Root objects are used to contain `Node` instances
 * and render them to specific output.
 */class Root implements Required<RootOptions> {

    /**
     * Defaults of root options
     */
    static defaults: RootOptions;

    constructor(options?: Readonly<RootOptions>);

    /**
     * The output buffer used by the root
     * (created internally)
     */
    readonly buffer: OutputBuffer;

    /**
     * The size of the root
     * (the size will affect the output buffer and
     * rendering boundary, so it can only be set
     * when creating the root object)
     */
    /**
     * @defaults (process.stdout.columns - 1) || 30
     */
    readonly width: number;
    /**
     * @defaults (process.stdout.rows - 1) || 20
     */
    readonly height: number;

    /**
     * The nodes to be rendered
     */
    childNodes: Node[];

    /**
     * The background charactor
     * (falsy values in output buffer will be
     * finally rendered as background charactors)
     */
    background: string;

    /**
     * Clear the buffer
     */
    clear(): void;

    /**
     * Compose the root
     * (that is, render all nodes to the output buffer)
     */
    compose(): void;

    /**
     * Render the output buffer to the given output stream
     * @param output the output stream (default: process.stdout)
     * @param resetCursor whether to reset the cursor to (0, 0)
     * before rendering (default: true)
     */
    render(output?: NodeJS.WriteStream, resetCursor?: boolean): void;

    /**
     * A utility method that invokes `clear()`, `compose()`
     * and `render()` in that order, with optional parameters
     * for `render()`. (In most cases, you just need to invoke
     * this method to update the buffer and output it)
     */
    tick(output?: WriteStream, resetCursor?: boolean): void;
}
```
