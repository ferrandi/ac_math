cmake_minimum_required(VERSION 3.16)

set(AC_MATH_INSTALL_DIR "${CMAKE_INSTALL_DATADIR}/${PANDA_INSTALL_NAMESPACE}/ac_math")
set(AC_MATH_INCLUDE_DIR "${CMAKE_INSTALL_INCLUDEDIR}/${PANDA_INSTALL_NAMESPACE}")
set(AC_MATH_INCLUDE_AC_DIR "${AC_MATH_INCLUDE_DIR}/ac_math")

set(AC_MATH_DATA_FILES
   LICENSE
   LICENSE_INSTALL
   NOTICE
   pdfdocs/ac_math_ref.pdf
)

set(AC_MATH_TOP_HEADERS
   include/ac_matrix.h
   include/ac_math.h
   include/hls_math.h
)

set(AC_MATH_AC_HEADERS
   include/ac_math/ac_abs.h
   include/ac_math/ac_arccos_cordic.h
   include/ac_math/ac_arcsin_cordic.h
   include/ac_math/ac_atan2_cordic.h
   include/ac_math/ac_atan_pwl.h
   include/ac_math/ac_chol_d.h
   include/ac_math/ac_cholinv.h
   include/ac_math/ac_determinant.h
   include/ac_math/ac_div.h
   include/ac_math/ac_hcordic.h
   include/ac_math/ac_hyperbolic_tan_pwl.h
   include/ac_math/ac_inverse_sqrt_pwl.h
   include/ac_math/ac_log_pwl.h
   include/ac_math/ac_math_ns.h
   include/ac_math/ac_matrixmul.h
   include/ac_math/ac_normalize.h
   include/ac_math/ac_pow_pwl.h
   include/ac_math/ac_qrd.h
   include/ac_math/ac_random.h
   include/ac_math/ac_reciprocal_pwl.h
   include/ac_math/ac_shift.h
   include/ac_math/ac_sigmoid_pwl.h
   include/ac_math/ac_sincos.h
   include/ac_math/ac_sincos_cordic.h
   include/ac_math/ac_sincos_lut.h
   include/ac_math/ac_sqrt.h
   include/ac_math/ac_sqrt_pwl.h
   include/ac_math/ac_tan_pwl.h
)

install(FILES ${AC_MATH_DATA_FILES}
        DESTINATION "${AC_MATH_INSTALL_DIR}")
install(FILES ${AC_MATH_TOP_HEADERS}
        DESTINATION "${AC_MATH_INCLUDE_DIR}")
install(FILES ${AC_MATH_AC_HEADERS}
        DESTINATION "${AC_MATH_INCLUDE_AC_DIR}")
