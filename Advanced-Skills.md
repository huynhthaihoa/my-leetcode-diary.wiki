# Table of Contents
1. [Dynamic Programming](#dynamic-programming)
2. [Divide and Conquer](#divide-and-conquer)
3. [Backtracking](#backtracking)
4. [Rolling Hash](#rolling-hash)
5. [Data Stream](#data-stream)
6. [Trie](#trie)
7. [Quickselect](#quickselect)
8. [Union Find](#union-find)

# Dynamic Programming
## Full list
https://leetcode.com/tag/dynamic-programming/
## Problem with solution
|Number|Difficulty|Title|Solution|Status|
|---|---|---|---|---|
|5|Medium|[Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-longest-palindromic-substring)|AC|
|53|Medium|[Maximum Subarray](https://leetcode.com/problems/maximum-subarray/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-maximum-subarray)|AC|
|62|Medium|[Unique Paths](https://leetcode.com/problems/unique-paths/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-unique-paths)|AC|
|63|Medium|[Unique Paths II](https://leetcode.com/problems/unique-paths-ii/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-unique-paths-ii)|AC|
|64|Medium|[Minimum Path Sum](https://leetcode.com/problems/minimum-path-sum/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-minimum-path-sum)|AC|
|70|Easy|[Climbing Stairs](https://leetcode.com/problems/climbing-stairs/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-climbing-stairs)|AC|
|91|Medium|[Decode Ways](https://leetcode.com/problems/decode-ways/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-decode-ways)|AC|
|97|Medium|[Interleaving String](https://leetcode.com/problems/interleaving-string/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-interleaving-string)|TLE (99/106)|
|118|Easy|[Pascal's Triangle](https://leetcode.com/problems/pascals-triangle/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-pascals-triangle)|AC|
|119|Easy|[Pascal's Triangle II](https://leetcode.com/problems/pascals-triangle-ii/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-pascals-triangle-ii)|AC|
|121|Easy|[Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-best-time-to-buy-and-sell-stock)|AC|
|122|Medium|[Best Time to Buy and Sell Stock II](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-best-time-to-buy-and-sell-stock-ii)|TLE (198/200)|
|139|Medium|[Word Break](https://leetcode.com/problems/word-break/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-word-break)|TLE (35/45)|
|198|Medium|[House Robber](https://leetcode.com/problems/house-robber/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-house-robber)|AC|
|279|Medium|[Perfect Squares](https://leetcode.com/problems/perfect-squares/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-perfect-squares)|AC|
|337|Medium|[House Robber III](https://leetcode.com/problems/house-robber-iii/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-house-robber-iii)|AC|
|357|Medium|[Count Numbers with Unique Digits](https://leetcode.com/problems/count-numbers-with-unique-digits/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-count-numbers-with-unique-digits)|AC|
|509|Easy|[Fibonacci Number](https://leetcode.com/problems/fibonacci-number/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-fibonacci-number)|AC|
|576|Medium|[Out of Boundary Paths](https://leetcode.com/problems/out-of-boundary-paths/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-out-of-boundary-paths)|TLE (80/94)|
|678|Medium|[Valid Parenthesis String](https://leetcode.com/problems/valid-parenthesis-string/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-valid-parenthesis-string)|AC|
|688|Medium|[Knight Probability in Chessboard](https://leetcode.com/problems/knight-probability-in-chessboard/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-knight-probability-in-chessboard)|AC|
|718|Medium|[Maximum Length of Repeated Subarray](https://leetcode.com/problems/maximum-length-of-repeated-subarray/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-maximum-length-of-repeated-subarray)|AC|
|845|Medium|[Longest Mountain in Array](https://leetcode.com/problems/longest-mountain-in-array/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-longest-mountain-in-array)|AC|
|871|Hard|[Minimum Number of Refueling Stops](https://leetcode.com/problems/minimum-number-of-refueling-stops/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-minimum-number-of-refueling-stops)|TLE (114/198)|
|931|Medium|[Minimum Falling Path Sum](https://leetcode.com/problems/minimum-falling-path-sum/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-minimum-falling-path-sum)|AC|
|1048|Medium|[Longest String Chain](https://leetcode.com/problems/longest-string-chain/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-longest-string-chain)|AC|
|1137|Easy|[N-th Tribonacci Number](https://leetcode.com/problems/n-th-tribonacci-number/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-n-th-tribonacci-number)|AC|
|1402|Hard|[Reducing Dishes](https://leetcode.com/problems/reducing-dishes/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-reducing-dishes)|AC|
|1578|Medium|[Minimum Time to Make Rope Colorful](https://leetcode.com/problems/minimum-time-to-make-rope-colorful/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-minimum-time-to-make-rope-colorful)|AC|
|1641|Medium|[Count Sorted Vowel Strings](https://leetcode.com/problems/count-sorted-vowel-strings/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-count-sorted-vowel-strings)|AC|
|1937|Medium|[Maximum Number of Points with Cost](https://leetcode.com/problems/maximum-number-of-points-with-cost/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-maximum-number-of-points-with-cost)|AC|
|2100|Medium|[Find Good Days to Rob the Bank](https://leetcode.com/problems/find-good-days-to-rob-the-bank/)|[C++](https://gist.github.com/huynhthaihoa/72e9e379d75dbff5615d22bc5a24ed15#file-find-good-days-to-rob-the-bank)|AC|

# Divide and Conquer
## Full list
https://leetcode.com/tag/divide-and-conquer/
## Problem with solution
|Number|Difficulty|Title|Solution|Status|
|---|---|---|---|---|
|53|Medium|[Maximum Subarray](https://leetcode.com/problems/maximum-subarray/)|[C++](https://gist.github.com/huynhthaihoa/11055aa4c751f431482267eeb39e6dd1#file-maximum-subarray)|AC|
|169|Easy|[Majority Element](https://leetcode.com/problems/majority-element/)|[C++](https://gist.github.com/huynhthaihoa/11055aa4c751f431482267eeb39e6dd1#file-majority-element)|AC|
|190|Easy|[Reverse Bits](https://leetcode.com/problems/reverse-bits/)|[C++](https://gist.github.com/huynhthaihoa/11055aa4c751f431482267eeb39e6dd1#file-reverse-bits)|AC|
|191|Easy|[Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits/)|[C++](https://gist.github.com/huynhthaihoa/11055aa4c751f431482267eeb39e6dd1#file-number-of-1-bits)|AC|
|215|Medium|[Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/)|[C++](https://gist.github.com/huynhthaihoa/11055aa4c751f431482267eeb39e6dd1#file-kth-largest-element-in-an-array)|AC|
|240|Medium|[Search a 2D Matrix II](https://leetcode.com/problems/search-a-2d-matrix-ii/)|[C++](https://gist.github.com/huynhthaihoa/11055aa4c751f431482267eeb39e6dd1#file-search-a-2d-matrix-ii)|AC|
|347|Medium|[Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)|[C++](https://gist.github.com/huynhthaihoa/11055aa4c751f431482267eeb39e6dd1#file-top-k-frequent-elements)|AC|

# Backtracking
## Full list
https://leetcode.com/tag/backtracking/
## Problem with solution
|Number|Difficulty|Title|Solution|Status|
|---|---|---|---|---|
|17|Medium|[Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/)|[C++](https://gist.github.com/huynhthaihoa/f63134af871834934d80a0bbebaf104c#file-letter-combinations-of-a-phone-number)|AC|
|39|Medium|[Combination Sum](https://leetcode.com/problems/combination-sum/)|[C++](https://gist.github.com/huynhthaihoa/f63134af871834934d80a0bbebaf104c#file-combination-sum)|AC|
| 46| Medium|[Permutations](https://leetcode.com/problems/permutations/)| [C++](https://gist.github.com/huynhthaihoa/367bb02ea0105c924c9c2a2ddeab47ff#file-permutations)| AC |
| 47| Medium|[Permutations II](https://leetcode.com/problems/permutations-ii/)| [C++](https://gist.github.com/huynhthaihoa/367bb02ea0105c924c9c2a2ddeab47ff#file-permutations-ii)| AC |
|78|Medium|[Subsets](https://leetcode.com/problems/subsets/)|[C++](https://gist.github.com/huynhthaihoa/f63134af871834934d80a0bbebaf104c#file-subsets)|AC|
|90|Medium|[Subsets II](https://leetcode.com/problems/subsets-ii/)|[C++](https://gist.github.com/huynhthaihoa/f63134af871834934d80a0bbebaf104c#file-subsets-ii)|AC|
|357|Medium|[Count Numbers with Unique Digits](https://leetcode.com/problems/count-numbers-with-unique-digits/)|[C++](https://gist.github.com/huynhthaihoa/f63134af871834934d80a0bbebaf104c#file-count-numbers-with-unique-digits)|AC|
|784|Medium|[Letter Case Permutation](https://leetcode.com/problems/letter-case-permutation/)|[C++](https://gist.github.com/huynhthaihoa/f63134af871834934d80a0bbebaf104c#file-letter-case-permutation)|AC|

# Rolling Hash
## Full list
https://leetcode.com/tag/rolling-hash/
## Problem with solution
|Number|Difficulty|Title|Solution|Status|
|---|---|---|---|---|
|187|Medium|[Repeated DNA Sequences](https://leetcode.com/problems/repeated-dna-sequences/)|[C++](https://gist.github.com/huynhthaihoa/869432814564558551eb3bf6600ed025#file-repeated-dna-sequences)|AC|
|718|Medium|[Maximum Length of Repeated Subarray](https://leetcode.com/problems/maximum-length-of-repeated-subarray/)|[C++](https://gist.github.com/huynhthaihoa/869432814564558551eb3bf6600ed025#file-maximum-length-of-repeated-subarray)|AC|
|1461|Medium|[Check If a String Contains All Binary Codes of Size K](https://leetcode.com/problems/check-if-a-string-contains-all-binary-codes-of-size-k/)|[C++](https://gist.github.com/huynhthaihoa/869432814564558551eb3bf6600ed025#file-check-if-a-string-contains-all-binary-codes-of-size-k)|AC|
|3034|Medium|[Number of Subarrays That Match a Pattern I](https://leetcode.com/problems/number-of-subarrays-that-match-a-pattern-i/)|[C++](https://gist.github.com/huynhthaihoa/869432814564558551eb3bf6600ed025#file-number-of-subarrays-that-match-a-pattern-i)|AC|

# Data Stream
## Full list
https://leetcode.com/tag/data-stream/
## Problem with solution
|Number|Difficulty|Title|Solution|Status|
|---|---|---|---|---|
|703|Easy|[Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/)|[C++](https://gist.github.com/huynhthaihoa/33a474cee56632ab8a81d8655aaac8d6#file-kth-largest-element-in-a-stream)|AC|
|933|Easy|[Number of Recent Calls](https://leetcode.com/problems/number-of-recent-calls/)|[C++](https://gist.github.com/huynhthaihoa/33a474cee56632ab8a81d8655aaac8d6#file-number-of-recent-calls)|AC|
|1352|Medium|[Product of the Last K Numbers](https://leetcode.com/problems/product-of-the-last-k-numbers/)|[C++](https://gist.github.com/huynhthaihoa/33a474cee56632ab8a81d8655aaac8d6#file-product-of-the-last-k-numbers)|TLE (31/33)|
|1472|Medium|[Design Browser History](https://leetcode.com/problems/design-browser-history/)|[C++](https://gist.github.com/huynhthaihoa/33a474cee56632ab8a81d8655aaac8d6#file-design-browser-history)|AC|

# Trie
## Full list
https://leetcode.com/tag/trie/
## Problem with solution
|Number|Difficulty|Title|Solution|Status|
|---|---|---|---|---|
| 14  | Easy  | [Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix/)  | [C++](https://gist.github.com/huynhthaihoa/c0270279f801ae5e608be42004676a9c#file-longest-common-prefix)  | AC  |
| 139  | Medium| [Word Break](https://leetcode.com/problems/word-break/)  | [C++](https://gist.github.com/huynhthaihoa/c0270279f801ae5e608be42004676a9c#file-word-break)  | TLE (35/45)|
|208 | Medium|[Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree/)|[C++](https://gist.github.com/huynhthaihoa/c0270279f801ae5e608be42004676a9c#file-implement-trie-prefix-tree)|AC|
| 211| Medium| [Design Add and Search Words Data Structure](https://leetcode.com/problems/design-add-and-search-words-data-structure/)  | [C++](https://gist.github.com/huynhthaihoa/c0270279f801ae5e608be42004676a9c#file-design-add-and-search-words-data-structure) | AC|

# Quickselect
## Full list
https://leetcode.com/tag/quickselect/
## Problem with solution
|Number|Difficulty|Title|Solution|Status|
|---|---|---|---|---|
| 215| Medium  |[Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/)| [C++](https://gist.github.com/huynhthaihoa/d00cd29fffe596e5892091fc6c5114f4#file-kth-largest-element-in-an-array)| AC  |
|347| Medium|[Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) |[C++](https://gist.github.com/huynhthaihoa/d00cd29fffe596e5892091fc6c5114f4#file-top-k-frequent-elements)|AC |

# Union Find
## Full list
https://leetcode.com/tag/union-find/
## Problem with solution
|Number|Difficulty|Title|Solution|Status|
|---|---|---|---|---|
| 128  | Medium  |[Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/)| [C++](https://gist.github.com/huynhthaihoa/2f14cad905b64e2eb9ddfd5204afaa4c#file-longest-consecutive-sequence)| AC  |
|886 | Medium|[Possible Bipartition](https://leetcode.com/problems/possible-bipartition/) |[C++](https://gist.github.com/huynhthaihoa/2f14cad905b64e2eb9ddfd5204afaa4c#file-possible-bipartition)|AC |
|2424| Medium|[Longest Uploaded Prefix](https://leetcode.com/problems/longest-uploaded-prefix/) |[C++](https://gist.github.com/huynhthaihoa/2f14cad905b64e2eb9ddfd5204afaa4c#file-longest-uploaded-prefix)|TLE (20/24)|