YOSYS ?= yosys
NEXTPNR ?= nextpnr-himbaechel
GMPACK ?= gmpack

.DELETE_ON_ERROR:
.PHONY: load clean

rot.bit: rot.config Makefile
	$(GMPACK) --spimode single $< $@

rot.config: rot.json rot.ccf Makefile
	$(NEXTPNR) --device CCGM1A1 --json $< -o ccf=rot.ccf -o out=$@ -o fpga_mode=speed --freq 12 --router router2

rot.json: rot.v Makefile
	$(YOSYS) -q -p "synth_gatemate -luttree -top top -json $@" $<

load: rot.bit
	./ice4pi_prog rot.bit

clean:
	rm -f rot.json rot.config rot.bit
