First you'll need an answer file; luckily I have one [here already laid out for you](https://raw.githubusercontent.com/Nthompson096/windows-10-automated/main/autounattend.xml) you can follow the rest of the guide [here honestly](https://github.com/Nthompson096/windows-10-automated#installing-adk)

Then you'll need to insert the following into the XML file

    <os>
      <type arch="x86_64" machine="q35">hvm</type>
      <loader readonly="yes" secure="yes" type="pflash">/usr/share/edk2/x64/OVMF_CODE.secboot.fd</loader>
    </os>