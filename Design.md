The design of the parser is to implement a lexer and tokenizer. Each character will be parsed as a lexeme, and each lexeme will compose a token based on a set of rules.


Once we have a queue (basically an ordered list) of Tokens, there is a pushdown accepter that transitions from state to state based on the sequence of tokens. If the accepter ends at an accepting State and all of the tokens are consumed, then the XML is accepted.