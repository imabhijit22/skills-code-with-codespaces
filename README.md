
import { useState } from "react";

// Initial list of books
const initialBooks = [
    { id: 1, title: "Dune", author: "Frank Herbert", favorite: false },
    { id: 2, title: "1984", author: "George Orwell", favorite: false },
    { id: 3, title: "The Hobbit", author: "J.R.R. Tolkien", favorite: false }
];

// Main application component
function App() {

    // State for storing the list of books
    const [books, setBooks] = useState(initialBooks);

    // State for storing input values
    const [title, setTitle] = useState("");
    const [author, setAuthor] = useState("");

    // Function to toggle the favorite status of a book
    function toggleFavorite(id) {

        // Update the selected book using its ID
        setBooks(previousBooks =>
            previousBooks.map(book => {
                if (book.id === id) {
                    return {
                        ...book,
                        favorite: !book.favorite
                    };
                }

                return book;
            })
        );
    }

    // Calculate the total number of favorite books
    const favoriteCount = books.filter(book => book.favorite).length;

    // Function to add a new book
    function addBook() {

        // Check if either input field is empty
        if (title.trim() === "" || author.trim() === "") {
            alert("Please enter the book title and author.");
            return;
        }

        // Add the new book to the existing list
        setBooks(previousBooks => {
            const newBook = {
                id: previousBooks.length + 1,
                title: title.trim(),
                author: author.trim(),
                favorite: false
            };

            return [...previousBooks, newBook];
        });

        // Clear the input fields
        setTitle("");
        setAuthor("");
    }

    // Render the main application
    return (
        <div>
            <h1>Book Tracker</h1>

            {/* Display the favorite counter */}
            <h3>{favoriteCount} books favorited</h3>

            {/* Input field for the book title */}
            <input
                type="text"
                placeholder="Enter book title"
                value={title}
                onChange={event => setTitle(event.target.value)}
            />

            {/* Input field for the author name */}
            <input
                type="text"
                placeholder="Enter author name"
                value={author}
                onChange={event => setAuthor(event.target.value)}
            />

            {/* Button to add a new book */}
            <button onClick={addBook}>Add Book</button>

            <hr />

            {/* Display all books using the BookCard component */}
            {
                books.map(book => (
                    <BookCard
                        key={book.id}
                        book={book}
                        onToggleFavorite={toggleFavorite}
                    />
                ))
            }
        </div>
    );
}

// Reusable component for displaying individual books
function BookCard({ book, onToggleFavorite }) {

    // Render the book details
    return (
        <div>
            {/* Display the title and favorite star */}
            <h2>
                {book.title} {book.favorite && "⭐"}
            </h2>

            {/* Display the author name */}
            <p>{book.author}</p>

            {/* Toggle favorite status when clicked */}
            <button onClick={() => onToggleFavorite(book.id)}>
                Favorite
            </button>

            <hr />
        </div>
    );
}

// Export the main App component
export default App;
