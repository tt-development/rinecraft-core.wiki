RentedChunk is a data class containing the owner, location, and duration of the rent period.

Declaration: 
* `public final class RentedChunk extends AbstractChunk implements Comparable<RentedChunk>`

Variables:
* `owner` - UUID of the owner.
* `chunkX`, `chunkY` - Location in the world
* `timeLeft` - Time left in the rent period.

Methods:
* `public int getTimeLeft()` - Time left in rent period.
* `public void adjustTime(int amount)` - Adjust the time left in the rent period.