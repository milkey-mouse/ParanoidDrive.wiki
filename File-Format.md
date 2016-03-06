The file format of ParanoidDrive needs to layer AES-256 encryption and bzip compression to store files securely and efficiently.

# File Name

The file extension of ParanoidDrive-encrypted files is `.nsa`, appended to the end of the original filename. When temp files are needed (i.e. while re-encrypting with a new key), the extension will be `.nsa.1`, `.nsa.2`, and so on.

**Examples:**

| In                              | Out                                 |
|---------------------------------|-------------------------------------|
| `world_domination_plans.txt`    | `world_domination_plans.txt.nsa`    |
| `already_has_extension.txt.nsa` | `already_has_extension.txt.nsa.nsa` |

| Before Re-Encryption             | During Re-Encryption               | After Re-Encryption              |
|----------------------------------|------------------------------------|----------------------------------|
| `world_domination_plans.txt.nsa` | `world_domination_plans.txt.nsa.1` | `world_domination_plans.txt.nsa` |
| `dank_memes.txt.nsa.1`           | `dank_memes.txt.nsa.2`             | `dank_memes.txt.nsa`             |

# Layout

For the purposes of this document, `byte` = `octet`

- 1 byte of metadata
    - 1 bit for if compression is enabled
    - The other 7 bits are reserved for future use, but should be set to zero
- 8 bytes for the file size
    - When checking if files are different, it first checks the file size. If they're the same, it has to do the more intensive hash check. Otherwise, the files are already deemed different, meaning the hash is only necessary 
    - Being able to store 18.44 exabyte files may seem excessive, but you have to be Future-Proof™! After all, "paranoid" is in the name.
- 28 bytes for a SHA-224 hash of the file
    - [The chance of this hash colliding is less than that of getting struck by lightning as you're elected President on your way to turn in your winning Powerball ticket.](http://stackoverflow.com/a/4014407/4183827)
    - The hash needs to be of the original unencrypted file (encrypted, of course), making it ever-so-slightly less secure for the sake of faster sync times.
- File contents
    - If encryption is enabled, this will be the original file contents bzipped and then encrypted.
    - Otherwise, this will be the original file contents encrypted.