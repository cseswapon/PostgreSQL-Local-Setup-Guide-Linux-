# PostgreSQL Local Setup Guide (Linux)

এই গাইডে দেখানো হবে:

1. PostgreSQL install করার পর
2. নতুন user create করা (username + password)
3. existing user এর username / password update করা
4. user delete করা

এই গাইডটা **local development** এর জন্য লেখা।

---

## 1. PostgreSQL Service Check

প্রথমে PostgreSQL চলছে কিনা দেখো:

```bash
sudo systemctl status postgresql
```

না চললে start করো:

```bash
sudo systemctl start postgresql
```

---

## 2. PostgreSQL Shell এ ঢোকা (system user দিয়ে)

```bash
sudo -u postgres psql
```

Prompt আসবে:

```text
postgres=#
```

---

## 3. New User Create (username + password)

ধরি:

* username: `postgrss`
* password: `Admin123`

```sql
CREATE USER postgrss WITH PASSWORD 'Admin123';
```

### User কে সব database access দেওয়ার জন্য (recommended for local dev)

```sql
ALTER USER postgrss WITH SUPERUSER;
```

---

## 4. Local Password Login Enable করা (IMPORTANT)

এই file edit করো:

```bash
sudo nano /etc/postgresql/*/main/pg_hba.conf
```

এই লাইন খুঁজে বের করো:

```text
local   all   all   peer
```

এটা change করো:

```text
local   all   all   md5
```

Save করে বের হয়ে PostgreSQL restart করো:

```bash
sudo systemctl restart postgresql
```

---

## 5. User Test (login check)

```bash
psql -U postgrss -h localhost -d postgres
```

Password চাইলে দাও:

```text
Admin123
```

Login হলে setup successful ✅

---

## 6. Existing User Password Update

যদি password change করতে চাও:

```sql
ALTER USER postgrss WITH PASSWORD 'NewPassword123';
```

---

## 7. Existing User Rename (Username Update)

ধরি:

* old username: `postgrss`
* new username: `postgresql`

```sql
ALTER USER postgrss RENAME TO postgresql;
```

এরপর চাইলে password আবার set করতে পারো:

```sql
ALTER USER postgresql WITH PASSWORD 'Admin123';
```

---

## 8. User Delete করা

⚠️ Delete করার আগে নিশ্চিত হও user কোনো active DB owner না।

```sql
DROP USER postgrss;
```

বা (rename করার পর):

```sql
DROP USER postgresql;
```

---

## 9. Prisma / App এর জন্য DATABASE_URL Example

```env
DATABASE_URL="postgresql://postgrss:Admin123@localhost:5432/your_db_name?schema=public"
```

বা rename করার পর:

```env
DATABASE_URL="postgresql://postgresql:Admin123@localhost:5432/your_db_name?schema=public"
```

---

## Notes (Important)

* Local development এ **superuser ব্যবহার করা ঠিক আছে**
* Production এ গেলে:

  * আলাদা user
  * Limited permission
  * Strong password ব্যবহার করো
