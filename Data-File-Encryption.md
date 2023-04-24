# Data File Encryption

## File encryption notes
[CIA Reading on file encryption](https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet)
[reading on sha hashes](https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/)

- an end to end encryption is an encryption that takes place before during and after data travels in the network and would be my preferred method of confidentiality.
- hash functions are used for the recipient to check if their files have been tampered with and is what I typically use or integrity.
- For availability that and a company would have to be willing to go through the extra effort to make those risks minimal.
- hashing creates a long line of numbers, letters and symbols based on what you put in, if the lines match on both ends then your data has not been tampered with
- hashing doesn't necessarily do anything that protects the file its sort of just like an address where you put it in the gps and when you get there you make sure you actually got to the place you wanted to get to. encryption actually protects the file, it blocks users, hides the file being transferred etc. so that attackers cant get sensitive info