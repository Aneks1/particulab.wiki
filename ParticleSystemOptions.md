# interface ParticleSystemOptions

## Properties

#### canvasSize : [vector](types.md#type-vector)

The resolution the canvas will be set to on load.

***

#### amount? : [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)

The amount of particles to be rendered.

***

#### colors? : ([RGBA](../structures/RGBA.md#class-rgba) | [HEX](../structures/HEX.md#class-hex))[]

The array of possible colors a particle can take.

***

#### fadeIn? : [FadeOptions](../options/FadeOptions.md#interface-fadeoptions)

Options for a fade in transition.

***

#### fadeOut? : [FadeOptions](../options/FadeOptions.md#interface-fadeoptions)

Options for a fade out transtion.

***

#### life? : [interval](types.md#type-interval)

The lifetime of a particle as a range of possible values.

***

#### opacity? : [interval](types.md#type-interval)

The opacity of a particle as a range of possible values.

***

#### size? : [interval](types.md#type-interval)

The size of a particle as a range of possible values.


***

#### shapes? : [shapes](../types.md#type-shapes)[]

An array of possible shapes a particle can take.

***

#### speed? : [vectorInterval](types.md#type-vectorinterval)

A 2D vector where x speed and y speed are taken as a range of possible values. 