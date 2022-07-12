# Cassettes
Cassettes are a simple tape format. They offer a linear data "stream" with only relative movements along the tape.

## Peripheral API
`hasTape(): boolean`

`read(characters: int): string`

`write(string): boolean`

`seek(offset: int): boolean`

`write`, and `seek` return a boolean indicating success, if it's true the operation completed as expected, otherwise it was interrupted by the end of the tape being reached.