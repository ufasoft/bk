x.bin: xmas26.mac
	RT11 MACRO /LIST:xmas26.LST xmas26.mac
	pclink11 /EXECUTE:xmas26.sav xmas26.OBJ
	bash -c "tail -c +717 xmas26.sav | head -c $$((4 + `od -An --skip-bytes=718 -N2 -d xmas26.sav`)) >$@"
