The ABLATE development wiki is a source for user provided notes, hints, and workarounds for building and using ABLATE.  Information contained in this wiki is not part of the main [documentation](https://ubchrest.github.io/ablate/) and is not included in PRs.  The main development documentation includes details and directions specific that that version of ABLATE and should be relatively timeless.  The wiki development notes is for temporary development notes and OS specific issues.

Links:
* [ABLATE Documentation ](https://ubchrest.github.io/ablate/)
* [Open Issues](https://github.com/UBCHREST/ablate/issues)
* [Mac Development Notes](Mac-Development-Notes)
* [CCR Development Notes](CCR-Development-Notes)
* [Windows WSL Step-by-Step](https://github.com/UBCHREST/ablate/wiki/Windows-WSL-Step-by-Step)

***

### ~~2021/07/05 PETSc Branch~~
ABLATE is now being built and tested against the latest PETSc main branch.  Check [The install directions for the latest tested commit.](https://ablate.dev/content/development/InstallingPETSc.html#install-petsc)

~~There is currently an incompatibility between the main PETSc branch and ABLATE.  For now you must checkout the the release branch of PETSc before configuring/building.~~

```bash
git checkout release
```


***

### ~~2021/08/04 TChem Configure~~

This TChem fix is no longer required.
~~To temporary fix the TChem configure issues replace `config/BuildSystem/config/packages/tchem.py` with the following updated script.~~ 

```python
import config.package

class Configure(config.package.Package):
  def __init__(self, framework):
    config.package.Package.__init__(self, framework)
    self.download          = ['git://https://bitbucket.org/jedbrown/tchem.git']
    self.gitcommit         = '81601d2'
    self.functions         = ['TC_getSrc']
    self.includes          = ['TC_interface.h']
    self.liblist           = [['libtchem.a']]
    return

  def setupDependencies(self, framework):
    config.package.Package.setupDependencies(self, framework)
    self.compilerFlags = framework.require('config.compilerFlags', self)
    self.mathlib       = framework.require('config.packages.mathlib',self)
    self.deps          = [self.mathlib]
    return

  def Install(self):
    import os

    libDir         = os.path.join(self.installDir, 'lib')
    includeDir     = os.path.join(self.installDir, 'include')
    shareDir       = os.path.join(self.installDir, 'share')

    args = []
    self.pushLanguage('C')
    args.append('CC="'+self.getCompiler()+'"')
    args.append('CFLAGS="'+self.updatePackageCFlags(self.getCompilerFlags())+'"')
    self.popLanguage()
    if hasattr(self.compilers, 'CXX'):
      self.pushLanguage('Cxx')
      args.append('CXX="'+self.getCompiler()+'"')
      args.append('CXXFLAGS="'+self.updatePackageCxxFlags(self.getCompilerFlags())+'"')
      self.popLanguage()
    
    args = ' '.join(args)

    conffile = os.path.join(self.packageDir, self.package)
    fd = open(conffile, 'w')
    fd.write(args)
    fd.close()

    if self.installNeeded(conffile):
      try:
        self.logPrintBox('Configuring TChem')
        output1,err1,ret1  = config.package.Package.executeShellCommand('cd '+self.packageDir+' && ./configure '+args, timeout=300, log = self.log)
      except RuntimeError as e:
        raise RuntimeError('Error running configure on TChem: '+str(e))
      try:
        self.logPrintBox('Compiling TChem; this may take several minutes')
        output2,err2,ret2  = config.package.Package.executeShellCommand('cd '+self.packageDir+' && make && cp include/TC_*.h %(includeDir)s && cp lib/libtchem* %(libDir)s' % dict(includeDir=includeDir,libDir=libDir), timeout=500, log = self.log)
        output2,err2,ret2  = config.package.Package.executeShellCommand('cd '+self.packageDir+' && cp data/periodictable.dat  %(shareDir)s' % dict(shareDir=shareDir) , timeout=60, log = self.log)
      except RuntimeError as e:
        raise RuntimeError('Error running make on TChem: '+str(e))
      self.postInstall(output1+err1+output2+err2,'tchem')
    return self.installDir


```