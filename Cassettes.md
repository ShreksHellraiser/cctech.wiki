Cassettes are a simple tape format. They offer a linear data "stream" with only relative movements along the tape. To add length to a tape right click with it in your hand and some extra tape in your inventory.

## Peripheral API
`hasTape(): boolean`

`read(characters: int): string`

`write(string): boolean`

`seek(offset: int): boolean`

`setLabel(label: string): boolean`

`clearLabel(): boolean`

`write`, and `seek` return a boolean indicating success, if it's true the operation completed as expected, otherwise it was interrupted by the end of the tape being reached. When the end of tape is reached during a `read` call the string will be cut off (so if you're at the end of the tape and attempt to read any amount of data, you'll receive an empty string).