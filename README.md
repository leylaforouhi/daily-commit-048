def longest_word(texT):
    words = text.split()
    return max(words, key=len)

if __name__ == "__main__":
    sample = "GitHub daily commits improve consistency"
    print(f"Longest word: {longest_word(sample)}")
