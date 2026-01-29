# BITCOIN-MINNING-SIMULATOR🥱🤑
BITCOIN MINNING HASHING-(SHA-256)USING R PROGRAMMING
library(digest)

# Function to calculate hash
calculate_hash <- function(data, prev_hash, nonce) {
  text <- paste(data, prev_hash, nonce, sep = "")
  digest(text, algo = "sha256")
}

# Mining function
mine_block <- function(data, prev_hash, difficulty = 4) {
  nonce <- 0
  repeat {
    hash <- calculate_hash(data, prev_hash, nonce)
    if (substr(hash, 1, difficulty) == paste(rep("0", difficulty), collapse = "")) {
      cat("✅ Block Mined!\n")
      cat("Hash:", hash, "\n")
      cat("Nonce:", nonce, "\n\n")
      return(list(data = data, hash = hash, nonce = nonce))
    }
    nonce <- nonce + 1
  }
}

# Blockchain Simulation🤩
blockchain <- list()

# Genesis Block
genesis <- mine_block("Genesis Block", "0")
blockchain[[1]] <- genesis

# Block 1
block1 <- mine_block("A pays B 5 BTC", genesis$hash)
blockchain[[2]] <- block1

# Block 2
block2 <- mine_block("B pays C 2 BTC", block1$hash)
blockchain[[3]] <- block2

cat("📦 Blockchain Successfully Created\n")

#OUTPUTS
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/40dac1b6-e457-4d40-9498-a9318bc074f1" />🤯

