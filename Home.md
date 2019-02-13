
Létrehozott/Módosított fájlok:

Teszt:
https://github.com/orsidudas/t4p4s/blob/basic/examples/test/test-basic.c

Tábla:
https://github.com/orsidudas/t4p4s/blob/basic/examples/basic_test_table.txt

P4 fájl:
https://github.com/orsidudas/t4p4s/blob/basic/examples/basic.p4

Controller:
https://github.com/orsidudas/t4p4s/blob/basic/src/hardware_dep/shared/ctrl_plane/dpdk_basic_controller.c

Config:
https://github.com/orsidudas/t4p4s/blob/basic/examples.cfg

Makefile:
https://github.com/orsidudas/t4p4s/blob/basic/src/hardware_dep/shared/ctrl_plane/Makefile

JSON errorhoz:
t4p4s.sh-ban a... 
verbosemsg "P4 compiler options: $(print_cmd_opts "${OPTS[p4opts]}")"
IFS=" " ...alá:
p4c-bm2-ss --p4v 16 --p4runtime-file ${OPTS[example]}.p4runtime --p4runtime-format text --toJSON ./build/.cache/${OPTS[example]}.p4.json examples/${OPTS[example]}.p4

