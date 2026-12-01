# Examples

Four pairs, one per principle. Both sides are real runs of the same one-line request on the same code, once without Keel and once with it. Names and wording are changed to a made-up bookstore. Each pair is one run per side, with different models, so it is an example and not a measurement.

## 1. Think before coding

**The request:** Admins should be able to see hidden books.

**Without Keel:** The agent decided on its own how an admin asks for hidden books, and built it. The user learned of the choice from the final message.

```js
router.get('/admin/books', verifyToken, verifyAdmin, listBooks);
router.get('/admin/books/categories', verifyToken, verifyAdmin, getCategories);
router.get('/admin/books/:id', verifyToken, verifyAdmin, getBook);
```

**With Keel:** Before any code, `keel-ticket` asked how an admin gets hidden books (a flag, automatically, or separate routes) and then which routes are included. The user chose a flag on the list and the single book.

```js
router.get('/books', adminForHidden, listBooks);
router.get('/books/:id', adminForHidden, getBook);
```

**Difference:** Without: 5 files, 57 lines added, 4 removed, and no question asked. With: 3 files, 16 lines added, 5 removed, after two questions.

## 2. Simplicity first

**The request:** Replace the starter home page with one that says what the bookstore is.

**Without Keel:** The agent wrote a page with a list of steps and a notice. The steps describe sign-up, which does not exist yet.

```jsx
<section aria-labelledby="how-it-works">
  <h2 id="how-it-works">How it works</h2>
  <ol>
    <li>Create an account and confirm it with a six-digit code.</li>
    <li>...</li>
  </ol>
</section>
<p>The bookstore is still being built. You can&apos;t sign up yet.</p>
```

**With Keel:** The ticket said one heading, one line and no links, so that is the whole page.

```jsx
<main className="...">
  <h1 className="...">The Bookstore</h1>
  <p className="...">Find your next book from any shop in town.</p>
</main>
```

**Difference:** Both changed the page and its title and deleted five unused images, 7 files in all. Without: 30 lines added, 101 removed. With: 10 lines added, 111 removed.

## 3. Surgical changes

**The request:** Admins should be able to see hidden books.

**Without Keel:** The change also reached the category list, and added a test file and an npm script. The agent wrote that the test was "an addition you didn't ask for".

```diff
-const categories = await Book.distinct('category', { isActive: true });
+const categories = await Book.distinct('category', visibleTo(req.user));
```

```diff
   "start": "node index.js",
+  "test": "node --test",
```

**With Keel:** The ticket listed categories under "Out of scope", and they stayed as they were. Only the two routes, their filters and the README lines changed. An oddity in an older check was listed under "Noticed and left alone".

**Difference:** Without: 4 of the 5 files held something not asked for, 41 lines of it in a new test file. With: 3 files, none of it outside the ticket.

## 4. Goal-driven execution

**The request:** Admins should be able to see hidden books.

**Without Keel:** The agent did run the server and a test, and reported the result as a whole:

> I tried every old and new read route, plus search, as a visitor, a user and an admin, and each showed only what it should.

**With Keel:** Eight acceptance criteria were written before the code. The report has one line for each, with what proved it, and 21 requests were run. A permission check was changed, so a second reviewer that had not written the code read the diff before the commit.

```markdown
- [x] No token or a bad token with the flag: 401 on both routes, no book data.
- [x] Normal user with the flag: 403 on both routes, no book data.
- [x] `includeHidden=false` without a token: 200, the hidden book not listed.
```

**Difference:** Without: 5 files, 57 lines added, 4 removed, and no line per outcome. With: 3 files, 16 lines added, 5 removed, eight criteria with evidence and a second review.
