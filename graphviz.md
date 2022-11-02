Compiling "dot" program from graphviz statically:

```bash
wget https://gitlab.com/api/v4/projects/4207231/packages/generic/graphviz-releases/6.0.2/graphviz-6.0.2.tar.gz
tar -xvf graphviz-6.0.2.tar.gz
cd graphviz-6.0.2
export LDFLAGS=-static
./configure
make
cd cmd/dot/
```
```bash
gcc -static  -g -O2 -Wall -Wextra -Wmissing-include-dirs -Wswitch-default -Wfloat-equal -Wundef -Wshadow -Wpointer-arith -Wbad-function-cast -Wcast-qual -Wconversion -Wstrict-prototypes -Wmissing-prototypes -Wnested-externs -Wtrampolines -Wlogical-op -Wno-unknown-pragmas -Wstrict-prototypes -Wpointer-arith -Wall -ffast-math   -L/usr/local/lib -o dot dot-dot.o dot-no_builtins.o -L/usr/local/lib  -ldl  -L/usr/lib64  -lz -lm ../../lib/cgraph/.libs/libcgraph.a  ../../lib/gvc/.libs/libgvc.a ../../lib/cdt/.libs/libcdt.a  ../../lib/xdot/.libs/libxdot.a ../../lib/pathplan/.libs/libpathplan.a -ldl -lexpat  -lm -lz
```