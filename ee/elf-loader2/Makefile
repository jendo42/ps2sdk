# _____     ___ ____     ___ ____
#  ____|   |    ____|   |        | |____|
# |     ___|   |____ ___|    ____| |    \    PS2DEV Open Source Project.
#-----------------------------------------------------------------------
# Copyright ps2dev - http://www.ps2dev.org
# Licenced under Academic Free License version 2.0
# Review ps2sdk README & LICENSE files for further details.

EE_OBJS = \
	elf.o \
	elf_loader_compat.o \
	elf_loader_reader.o \
	elf_loader_stdio.o \
	ldrsrc.o

include $(PS2SDKSRC)/Defs.make
include $(PS2SDKSRC)/ee/Rules.lib.make
include $(PS2SDKSRC)/ee/Rules.make
include $(PS2SDKSRC)/ee/Rules.release

$(PS2SDKSRC)/tools/bin2c/bin/bin2c: $(PS2SDKSRC)/tools/bin2c
	$(MAKEREC) $<

# Rebuild the stub when its sources change: without prerequisites an existing
# (possibly stale) stub would be reused forever and embedded with bin2c.
src/ldrsrc/bin/ldrsrc.bin: $(wildcard $(PS2SDKSRC)/ee/elf-loader2/src/ldrsrc/src/* $(PS2SDKSRC)/ee/elf-loader2/src/ldrsrc/include/* $(PS2SDKSRC)/ee/elf-loader2/src/ldrsrc/linkfile $(PS2SDKSRC)/ee/elf-loader2/src/ldrsrc/Makefile)
	$(MAKEREC) src/ldrsrc

$(EE_OBJS_DIR)ldrsrc.c: src/ldrsrc/bin/ldrsrc.bin $(PS2SDKSRC)/tools/bin2c/bin/bin2c
	$(PS2SDKSRC)/tools/bin2c/bin/bin2c $< $@ ldrsrc

$(EE_OBJS_DIR)ldrsrc.o: $(EE_OBJS_DIR)ldrsrc.c
	$(DIR_GUARD)
	$(EE_C_COMPILE) $< -c -o $@

clean::
	$(MAKEREC) src/ldrsrc clean

.NOTPARALLEL:: \
	$(PS2SDKSRC)/tools/bin2c/bin/bin2c \
	src/ldrsrc/bin/ldrsrc.bin
