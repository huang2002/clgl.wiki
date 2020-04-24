# Shaders

```ts
/**
 * A shader accepts the position to shade in the buffer
 * and returns a charactor to be put at the position
 */type Shader = (x: number, y: number) => string | null | undefined;

/**
 * This namespace contains the built-in shader generators
 * which help you easily create common shaders
 */namespace Shaders {

    /**
     * Create a shader that always returns the given string
     */
    const Pure: (charactor: string) => Shader;

    /**
     * The type of the options for `Shaders.Pattern`
     */
    type PatternOptions = Partial<{
        /**
         * Whether to repeat the pattern horizontally
         * @default true
         */
        repeatX: boolean;
        /**
         * Whether to repeat the pattern vertically
         * @default true
         */
        repeatY: boolean;
    }>;

    /**
     * Create a shader that shades the given pattern
     * @param pattern an array of strings or string arrays describing the pattern
     * @param options optional options
     * @example
     * ```js
     * // expect:
     * // 01010101...
     * // 01010101...
     * // 01010101...
     * // ...
     * const patternA = Shaders.Pattern(['01']);
     *
     * // expect:
     * // 01010101...
     * // 10101010...
     * // 01010101...
     * // ...
     * const patternB = Shaders.Pattern(['01', '10']);
     *
     * // expect:
     * // \/\/\/\/...
     * // /\/\/\/\...
     * // \/\/\/\/...
     * // ...
     * const patternC = Shaders.Pattern([
     *     ['\\', '/'],
     *     ['/', '\\'],
     * ]);
     * ```
     */
    const Pattern: (pattern: (string | string[])[], options?: Partial<{
        /**
         * Whether to repeat the pattern horizontally
         * @default true
         */
        repeatX: boolean;
        /**
         * Whether to repeat the pattern vertically
         * @default true
         */
        repeatY: boolean;
    }> | undefined) => Shader;

    /**
     * Defaults of the options for `Shaders.Pattern`
     */
    const patternDefaults: Required<PatternOptions>;
}
```
