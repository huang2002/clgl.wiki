# Node

```ts
type NodeOptions = Partial<{
    visible: boolean;
    left: number;
    top: number;
    width: number;
    height: number;
    shader: Shader | null;
    fixedOrigin: boolean;
    childNodes: Node[];
}>;

/**
 * CLGL uses nodes to manage graphic objects.
 * Each node has some properties indicating how
 * it should be rendered, such as its left/top
 * position and shader. (You will need a root
 * to contain your nodes and render them to
 * specific output, such as the console.)
 */class Node implements Required<NodeOptions> {

    /**
     * Defaults of node options
     */
    static defaults: NodeOptions;

    constructor(options?: Readonly<NodeOptions>);

    /**
     * Whether the node (and its child nodes) should be visible
     * @default true
     */
    visible: boolean;

    /**
     * The offset of the node from the left of root
     * @default 0
     */
    left: number;

    /**
     * Th offset of the node from the top of root
     * @default 0
     */
    top: number;

    /**
     * The width of the node
     * @default 1
     */
    width: number;

    /**
     * The height of the node
     * @default 1
     */
    height: number;

    /**
     * The shader to use (built-in shader generator are
     * available under the `Shaders` namespace; nothing
     * will be rendered if this is set to `null`)
     * @default null
     */
    shader: Shader | null;

    /**
     * Child nodes
     */
    childNodes: Node[];

    /**
     * Whether the shading origin should be fixed
     * (see explanation section in shader docs)
     * @default false
     */
    fixedOrigin: boolean;

    /**
     * Render the node to the output buffer
     * (this will be invoked automatically by roots)
     */
    render(output: OutputBuffer): void;
}
```
