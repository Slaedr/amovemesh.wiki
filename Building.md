Refer to README.md in the top level source directory for general building instructions. This file is for some caveats.

Building with PastiX support throught Eigen3
============================================
If using a different version of Eigen3 than the one in the source tree here, keep in mind that you may need to comment out two function definitions in {EIGEN_DIR}/Eigen/src/PaStiXSupport/PaStiXSupport.h.
They are

    void eigen_pastix(pastix_data_t **pastix_data, int pastix_comm, int n, int *ptr, int *idx, std::complex<float> *vals, int *perm, int * invp, std::complex<float> *x, int nbrhs, int *iparm, double *dparm)
    {
      if (n == 0) { ptr = NULL; idx = NULL; vals = NULL; }
      if (nbrhs == 0) {x = NULL; nbrhs=1;}
      c_pastix(pastix_data, pastix_comm, n, ptr, idx, reinterpret_cast<COMPLEX*>(vals), perm, invp, reinterpret_cast<COMPLEX*>(x), nbrhs, iparm, dparm); 
    }
  
    void eigen_pastix(pastix_data_t **pastix_data, int pastix_comm, int n, int *ptr, int *idx, std::complex<double> *vals, int *perm, int * invp, std::complex<double> *x, int nbrhs, int *iparm, double *dparm)
    {
      if (n == 0) { ptr = NULL; idx = NULL; vals = NULL; }
      if (nbrhs == 0) {x = NULL; nbrhs=1;}
      z_pastix(pastix_data, pastix_comm, n, ptr, idx, reinterpret_cast<DCOMPLEX*>(vals), perm, invp, reinterpret_cast<DCOMPLEX*>(x), nbrhs, iparm, dparm); 
    }

Essentially, the complex-number versions are the problem.