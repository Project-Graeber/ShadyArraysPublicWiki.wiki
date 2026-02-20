## Where are the Booleans?
Due to inconsistencies in underlying tooling, ShadyArrays does not have Booleans; it uses integers instead. Logical operations are performed bitwise where applicable. Behaviour essentially matches what you would expect from all general purpose programming languages.

## What are float4 and what do they do?
The GPU has built-in facilities to apply common functions to short vectors. Float4 is essentially 4 floats in a row. Useful if you want to do RGBA calculations or spatial calculations. Float2 and Float3 exist too, but again, due to poor generalizability between them, only float4 is used in ShadyArrays. For most practical purposes, a float4 can do what a float3 would.