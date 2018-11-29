RentedChunk is a data class containing the owner, location, and duration of the rent period.

Declaration: 
* `public final class RentedChunk extends AbstractChunk implements Comparable<RentedChunk>`

Variables:
* `timeLeft` - Time left in the rent period.
* See `AbstractChunk`

Methods:
* `public int getTimeLeft()` - Time left in rent period.
* `public void adjustTime(int amount)` - Adjust the time left in the rent period.
* `public int compareTo(RentedChunk chunk)` - Used for comparing rent times.
* See `AbstractChunk`