`/* 
lfsr.h

Author: David Kang

Short description of this file: LFSR class definition. I added
an extra member function int getTap() which returns the tap data
member. Since I cannot access tap directly as it is private, getTap()
simply does nothing but return tap.

LFSR class declaration. Blueprint and API for LFSR objects.
*/

#include <string>
#include "picture.h"

class LFSR {
private:
   int N;   // number of bits in the LFSR
   int* reg;   // reg[i] = ith bith of LFSR, reg[0] rightmost
   int tap;   // index of the tap bit

public:
   // constructor to create LFSR with the given initial seed and tap
   LFSR(std::string seed, int t);
   
   ~LFSR();

   // return a string representation of the LFSR
   std::string to_string();
   
   // simulate one step and return the new bit as 0 or 1
   int step();
   
   // simulate k steps and return k-bit integer
   int generate(int k);

   /* gets the index of the tap bit since I cannot access the private
      data member tap directly */
   int getTap();
};`

