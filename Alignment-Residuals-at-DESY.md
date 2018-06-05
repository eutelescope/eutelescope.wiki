Depending on the average distance between planes, heuristic values for a DESY testbeam set-up are. Results are in µm if the units are used as indicated. **Processors will take mm, so please make sure to convert to this.**

# Initial Alignment Step

#### Distance between planes less than 3 cm:
`res = 20. - eBeam[GeV]*1.5`

#### Distance between planes between 3 cm and 10 cm:
If beam energy is larger than 10 GeV:

`res = 6.`

If below:

`res = 50. - eBeam[GeV]*3.8`

#### Distance above 10 cm:
If beam energy is larger than 11 GeV:

`res = 8.`

If below:

`res = 100. - eBeam[GeV]*8`

# Subsequent Alignment Steps

#### Distance between planes less than 3 cm:
`res = 4.4 - eBeam[GeV]*0.1`

#### Distance between planes between 3 cm and 10 cm:
If energy below 10 GeV:

`res = 50. - eBeam[GeV]*3.8`

If energy above 10 GeV:

`res = 6.`

#### Distance above 10 cm:
`res = 18. - eBeam[GeV]*1.5`