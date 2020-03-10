This documents the off-by-one bug fixed in commit b4408eefc1ff8183b24c29ac9421b364d3ff126e.

This loop in AuthenticateUserPassword has an insidious off-by-one bug! 
The first time through the loop the #1 position of newHashBytes is being compared; it should start by comparing the 0th byte! This was testing bytes 1-31 of an array with 0-31 bytes. It never regarded the first byte! 

            for (int i = 1; i < HASH_LENGTH; i++)
            {
                if (hashBytes[i + SALT_LENGTH] != newHashBytes[i])
                {
                    return false;
                }
            }

            return true;

The loop and the return value have been changed to this:

            int newHashBytesPosition = 0;
            for (int hashBytesPosition = SALT_LENGTH; 
                     hashBytesPosition < SALT_LENGTH + HASH_LENGTH; 
                     hashBytesPosition++)
            {
                if (hashBytes[hashBytesPosition] != newHashBytes[newHashBytesPosition])
                {
                    return false;
                }
                newHashBytesPosition++;
            }

            // Hash seems equal but ensure all bytes were tested. 
            return newHashBytesPosition == HASH_LENGTH;