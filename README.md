The PandA/Bambu ac_math library is a derived work from the original
Algorithmic C (tm) Math Library distributed within the Open-Source
High-Level Synthesis IP Libraries by Mentor Graphics Corporation.
This work has been derived from the source code distributed at
https://github.com/hlslibs/ac_math.

The following copyright notice apply to the original sources of the
ac_math library:

(1)
  Copyright 2018 Mentor Graphics Corporation

  Licensed under the Apache License, Version 2.0 (the "License");
  you may not use this file except in compliance with the License.
  You may obtain a copy of the License at

      http://www.apache.org/licenses/LICENSE-2.0

  Unless required by applicable law or agreed to in writing, software
  distributed under the License is distributed on an "AS IS" BASIS,
  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
  See the License for the specific language governing permissions and
  limitations under the License.

----------------------------------------------------------------------

Specific changes to the original sources are reported in each file.
Changes to the original source code includes the following:

  - Modifications to allow compilation of the code with Clang/LLVM compilers

  - Modifications to allow the source code to become a proper hardware
    implementation through HLS

PandA/Bambu modifications and additions are Copyright (C) 2018-2026
Politecnico di Milano.

The PandA/Bambu ac_math library, including the PandA/Bambu modifications and
additions, is licensed under the Apache License, Version 2.0, with the BAMBU
exceptions stated in the LICENSE file.

Running tests
-------------

The regression tests can be launched through:

  ./ac_math_test.sh [output-directory] [make-options-and-variables]

The script expects the companion ac_types checkout to be available next to this
repository, using `../ac_types/include` as the AC Datatypes include directory.
If `output-directory` is omitted, the script creates and uses
`out_ac_math_test`. If the first argument starts with `-`, it is treated as a
make option and the default output directory is used.

Examples:

  ./ac_math_test.sh
  ./ac_math_test.sh out_ac_math_test -j8
  ./ac_math_test.sh `mktemp -d /tmp/ac_math_XXX` CXX=clang++ CXXUSERFLAGS="-std=c++17" -j8
