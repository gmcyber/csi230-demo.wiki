Week 4 - Prep Discussion Highlights

# use of cat and grep
```bash
curl http://www.gutenberg.org/files/11/11-0.txt -o alice-in-wonderland.txt
curl http://www.gutenberg.org/files/2701/2701-0.txt -o moby-dick.txt
grep alice *.txt
grep -i alice *.txt
cat moby* | grep Moby

split -l 1000 moby-dick.txt

cat xa* | md5sum
md5sum moby-dick.txt 
cat xa? > moby2.txt
md5sum moby2.txt
```

# tee
```
host google.com | grep "has address"
host google.com | grep "has address" | tee -a lookups.txt
host champlain.edu | grep "has address" | tee -a lookups.txt
host reddit.com | grep "has address" | tee -a lookups.txt
cat lookups.txt 

```

# linux tutorial
* https://www.udemy.com/topic/linux/free/
* https://www.javatpoint.com/linux-tutorial
* https://www.tecmint.com/free-online-linux-learning-guide-for-beginners/
* http://www.linuxcommand.org/
* https://www.tutorialspoint.com/unix_terminal_online.php
