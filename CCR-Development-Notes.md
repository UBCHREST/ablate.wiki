### 2021/07/06 TChem on CCR
After building PETSc (with TChem) and trying to build ABLATE you may receive an error linking TChem as a result of missing the -fPIC flag. 

```bash
/usr/bin/ld: /projects/academic/ped3/petsc/arch-linux-c-debug/lib/libtchem.a(TC_main.o): relocation R_X86_64_32S against `.rodata' can not be used when making a shared object; recompile with -fPIC
/usr/bin/ld: /projects/academic/ped3/petsc/arch-linux-c-debug/lib/libtchem.a(TC_kmodint.o): relocation R_X86_64_32 against `.rodata.str1.1' can not be used when making a shared object; recompile with -fPIC
```

It looks like compile flags are not being passed to the TChem configure.  A temporary workaround is to fix the configure script `petsc/config/BuildSystem/config/packages/tchem.py`.  Replace line 38 with:
```python
    args = ' '.join(args)
```
