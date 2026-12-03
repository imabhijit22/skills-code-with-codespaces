
import { useState } from "react";

const initialBooks = [
    { id: 1, title: "Dune", author: "Frank Herbert", favorite: false },
    { id: 2, title: "1984", author: "George Orwell", favorite: false },
    { id: 3, title: "The Hobbit", author: "J.R.R. Tolkien", favorite: false }];

function App() {

    const [books, setBooks] = useState(initialBooks);

    const [title, setTitle] = useState("");
    const [author, setAuthor] = useState("");

    function toggleFavorite(id) {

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

    const favoriteCount = books.filter(book => book.favorite).length;

    function addBook() {

        if (title.trim() === "" && author.trim() === "") {
            alert("Please enter the Book Title and Author Name");
            return;
        }

        if (title.trim() === "") {
            alert("Please enter the Book Title");
            return;
        }

        if (author.trim() === "") {
            alert("Please enter the Author Name");
            return;
        }

        setBooks(previousBooks => {
            const newBook = {
                id: previousBooks.length + 1,
                title: title.trim(),
                author: author.trim(),
                favorite: false
            };

            return [...previousBooks, newBook];
        });

        setTitle("");
        setAuthor("");
    }

    return (
        <div>

            {/* Center the heading, counter and input fields */}
            <div style={{ textAlign: "center" }}>

                {/* Display the enlarged and underlined heading */}
                <h1 style={{ fontSize: "40px", textDecoration: "underline" }}>
                    Book Tracker
                </h1>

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

            </div>

            <br />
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

function BookCard({ book, onToggleFavorite }) {

    return (
        <div>

            {/* Display the title and favorite star */}
            <h2>
                {book.title} {book.favorite && "⭐"}
            </h2>

            {/* Display the author name */}
            <p>{book.author}</p>

            {/* Toggle favorite status and update button text */}
            <button onClick={() => onToggleFavorite(book.id)}>
                {book.favorite ? "Unfavorite" : "Favorite"}
            </button>

            <hr />

        </div>
    );
}

export default App;
