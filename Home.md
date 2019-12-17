# Differences between IVCTool and dis-ivct-org

To adapt the IVCT framework to DIS federations, some adaptations to the BaseModel class have been performed. These changes removed dependencies to HLA and created the GenericTestCase, replacing the HLA-linked AbstractTestCase class in the TestEngine. The DISAbstractTestCase now contains the testing logic rather than the base model, creating a more coherent structure.

The DIS implementation, DISAbstractTestCase is part of the models-encoders project in order to keep the IVCT Framework agnostic, free from HLA or DIS. The  DISAbstractTestCase contains the DisManager responsible to connecting to a DIS federation and collecting the Pdus, transferring them towards java representations as described in the GrimRprFom.

The building process for the DIS implementation of IVCT is almost the same, besides setting up the dependencies. Where previously Pitch needed to be installed and referred to with the proper path, now simple java libraries in a .jar format are sufficient. open-dis-java was selected to offer DIS capabilities, as it covers both DIS6 and DIS7 if an upgrade needs to be performed in the future. The dis-enums project contains useful references to the dead reckoning algorithms and other enum values for DIS.

Setting up these dependencies is done through modifying the following .gradle fights in order to enter the full path to the open-dis and dis-enums .jar files. These files are present in the delivered IVCT repository. 