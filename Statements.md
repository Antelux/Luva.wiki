## If-else-statements
if <condition> { <statement> }
if <condition> { <statement> } else { <statement> }
if <condition> { <statement> } elseif <condition> { <statement> }
if <condition> { <statement> } elseif <condition> { <statement> } else { <statement> }

## Unless statements
unless <condition> { <statement> }

## Switch statements 

## Guard statements
guard <condition> else { <statement> }

## Try and catch statements
try { <statement> }
try { <statement> } catch { <statement> } // Where e is the default value of the error.
try { <statement> } catch <string: errorName> { <statement> }
try { <statement> } catch <string: errorName> { <statement> } catch { <statement> }

## With statements
with var1, var2, ... = x, y, ... { <statement> }
with var1, var2, ... = x, y, ... { <statement> } catch { <statement> } // Where e is the default value of the error.
with var1, var2, ... = x, y, ... { <statement> } catch <string: errorName> { <statement> }
with var1, var2, ... = x, y, ... { <statement> } catch <string: errorName> { <statement> } catch { <statement> }