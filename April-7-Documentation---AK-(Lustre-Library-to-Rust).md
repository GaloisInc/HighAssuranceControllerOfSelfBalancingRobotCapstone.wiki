1. Creating Lustre PID library to use in Rust
   1. Wrote a library that can be compiled in Kind2, but fails to compile in Rust

  **Error Message:**
  `Some equations use undefined variables`

   2. Both variables are related to the function I am using. Rewrite Lustre code using `node` instead of `function`, same issue.
   3. Tried replacing hardcoded `1000.0` values with inputs/outputs didn't work.
   4. Replacing function with inline code resolved the issue.
