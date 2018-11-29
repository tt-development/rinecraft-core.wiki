RentedChunk is a data class containing the owner, location, and duration of the rent period.

Declaration: 
* `public final class RentedChunk extends AbstractChunk implements Comparable<RentedChunk>`

Members:
* `owner` - UUID of the owner.
* `chunkX`, `chunkY` - Location in the world
* `timeLeft` - Time left in the rent period.