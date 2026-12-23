# Stormy

Stormy is a minimalistic ORM based SQLite database API.

```go
import (
	"log"

	"github.com/PaulioRandall/stormy-go"
)

func Example() {
	type Player struct {
		Id     int
		Name   string
		Rating float64
	}

	st, err := stormy.Open(":memory:")
	if err != nil {
		log.Fatal(err)
	}
	defer st.Close()

	err = st.Put(
		Player{
			Id:     1,
			Name:   "Alice",
			Rating: 1.1,
		},
		Player{
			Id:     2,
			Name:   "Bob",
			Rating: 2.2,
		},
		Player{
			Id:     3,
			Name:   "Charlie",
			Rating: 3.3,
		},
	)
	if err != nil {
		log.Fatal(err)
	}

	// Point of interest.
	bob, found, err := st.Get(Player{}, "Id = ?", 2)
	if err != nil {
		log.Fatal(err)
	}

	fmt.Printf("Found: %v\n", found)
	fmt.Printf("%d: %s\n", bob.Id, bob.Name)
	// Output:
	// Found: true
	// 2: Bob
}
```
