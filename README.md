# Autocomplete Trie System

## Overview
Implemented a Trie-based autocomplete system in C++, supporting fast insertion, search, and prefix-based suggestions.

## Features
- Insert words into Trie
- Search for exact words
- Autocomplete: return all words starting with a prefix
- Optional: frequency-based ranking for top suggestions

## Usage
```cpp
Trie trie;
trie.insert("hello");
trie.insert("help");
vector<string> suggestions = trie.autocomplete("he");
