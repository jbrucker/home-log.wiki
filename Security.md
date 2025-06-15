

### Password Security

Passwords should be stored as salted hashes.  Good hashing algorithms, from strongest to weakest, are:

1. **Argon2** (especially Argon2id) — **Strongest**  
   - Winner of the Password Hashing Competition; memory-hard, highly configurable, and resistant to GPU/ASIC attacks.

2. **scrypt**  
   - Also memory-hard and resistant to hardware attacks, but less flexible and slightly older than Argon2.

3. **bcrypt**  
   - Very well-tested and widely used, but less resistant to modern hardware attacks than Argon2 and scrypt.

4. **PBKDF2** — **Weakest**  
   - Not memory-hard; more vulnerable to brute-force attacks with specialized hardware, but still secure with **high iteration counts**.  But why choose it?  A "high iteration count" today may not be good enough in a few years.
