# smart-bookmark-app 

## 🧠 Challenges Faced & How I Solved Them

### 1. Google OAuth redirect errors on deployment
**Problem:**  
After deploying to Vercel, Google login failed with redirect URL mismatch errors.

**Solution:**  
I added the Vercel production URLs to Supabase:
- `https://my-app.vercel.app`
- `https://my-app.vercel.app/dashboard`  
under **Supabase → Authentication → URL Configuration**.  
This fixed the OAuth redirect issue in production.

---

### 2. Bookmarks not updating in real-time
**Problem:**  
After adding or deleting bookmarks, the UI only updated after refreshing the page.

**Solution:**  
- Enabled **Realtime** for the `bookmarks` table in Supabase.
- Subscribed to `postgres_changes` in the dashboard page using:
  ```ts
  supabase
    .channel('bookmarks-realtime')
    .on('postgres_changes', { event: '*', schema: 'public', table: 'bookmarks' }, fetchBookmarks)
    .subscribe()
