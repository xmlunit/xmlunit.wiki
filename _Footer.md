<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<!DOCTYPE XsteelModel SYSTEM "XsteelModelEx.dtd">
<XsteelModel>
    <Profiles>
        <Profile>
            <Name>PHI550-1015.8-14-16*400</Name>
            <CustomProfile>
                <CrossSection XPos="0.000">
                    <Polygon>
                        <Vertex>
                            <Vector3D X="-200.0000" Y="-507.9000" Z="0.0000"/>
                        </Vertex>
                        <Vertex>
                            <Vector3D X="200.0000" Y="-507.9000" Z="0.0000"/>
                        </Vertex>
                        <Vertex>
                            <Vector3D X="200.0000" Y="-491.9000" Z="0.0000"/>
                        </Vertex>
                        <Vertex>
                            <Vector3D X="7.0000" Y="-491.9000" Z="0.0000"/>
                        </Vertex>
                        <Vertex>
                            <Vector3D X="7.0000" Y="26.1000" Z="0.0000"/>
                        </Vertex>
                        <Vertex>
                            <Vector3D X="200.0000" Y="26.1000" Z="0.0000"/>
                        </Vertex>
                        <Vertex>
                            <Vector3D X="200.0000" Y="42.1000" Z="0.0000"/>
                        </Vertex>
                        <Vertex>
                            <Vector3D X="-200.0000" Y="42.1000" Z="0.0000"/>
                        </Vertex>
                        <Vertex>
                            <Vector3D X="-200.0000" Y="26.1000" Z="0.0000"/>
                        </Vertex>
                        <Vertex>
                            <Vector3D X="-7.0000" Y="26.1000" Z="0.0000"/>
                        </Vertex>
                        <Vertex>
                            <Vector3D X="-7.0000" Y="-491.9000" Z="0.0000"/>
                        </Vertex>
                        <Vertex>
                            <Vector3D X="-200.0000" Y="-491.9000" Z="0.0000"/>
                        </Vertex>
                    </Polygon>
                </CrossSection>
                <CrossSection XPos="1.000">
                    <Polygon>
                        <Vertex>
                            <Vector3D X="-200.0000" Y="-507.9000" Z="1.0000"/>
                        </Vertex>
                        <Vertex>
                            <Vector3D X="200.0000" Y="-507.9000" Z="1.0000"/>
                        </Vertex>
                        <Vertex>
                            <Vector3D X="200.0000" Y="-491.9000" Z="1.0000"/>
                        </Vertex>
                        <Vertex>
                            <Vector3D X="7.0000" Y="-491.9000" Z="1.0000"/>
                        </Vertex>
                        <Vertex>
                            <Vector3D X="7.0000" Y="491.9000" Z="1.0000"/>
                        </Vertex>
                        <Vertex>
                            <Vector3D X="200.0000" Y="491.9000" Z="1.0000"/>
                        </Vertex>
                        <Vertex>
                            <Vector3D X="200.0000" Y="507.9000" Z="1.0000"/>
                        </Vertex>
                        <Vertex>
                            <Vector3D X="-200.0000" Y="507.9000" Z="1.0000"/>
                        </Vertex>
                        <Vertex>
                            <Vector3D X="-200.0000" Y="491.9000" Z="1.0000"/>
                        </Vertex>
                        <Vertex>
                            <Vector3D X="-7.0000" Y="491.9000" Z="1.0000"/>
                        </Vertex>
                        <Vertex>
                            <Vector3D X="-7.0000" Y="-491.9000" Z="1.0000"/>
                        </Vertex>
                        <Vertex>
                            <Vector3D X="-200.0000" Y="-491.9000" Z="1.0000"/>
                        </Vertex>
                    </Polygon>
                </CrossSection>
            </CustomProfile>
        </Profile>
    </Profiles>
    <Structure Id="ID5B30795D-0000-0001-3135-323939303334" LinearUnit="MILLIMETER">
        <Name>Model11.xml</Name>
        <Extrema>
            <MinPoint>
                <Vector3D X="-200.0000" Y="57833.8642" Z="44.0000"/>
            </MinPoint>
            <MaxPoint>
                <Vector3D X="200.0000" Y="58775.0000" Z="9330.6041"/>
            </MaxPoint>
        </Extrema>
        <Part Id="ID5AED192C-0000-AB4C-3135-323534393037" Class="3" PartNumber="归属构件编号：    2GZ-21
截面规格：        PHI550-1015.8
构件重量(kg):         2417
构件表面积：         40.90
构件长度（mm）：     9710
零件编号：        2H-1
零件材质：        Q345B
零件板材长度：       9287
构件ID号：     ID5AED192C-0000-AB4D-3135-323534393037
零件板材厚度：         941
零件重量：            1612" PartNumberSerie="1" PartNumberPrefix="2H-">
            <Location>
                <Origin>
                    <Vector3D X="-0.0000" Y="58500.0000" Z="44.0000"/>
                </Origin>
                <XAxis>
                    <Vector3D X="0.0000" Y="0.0000" Z="1.0000"/>
                </XAxis>
                <YAxis>
                    <Vector3D X="0.0000" Y="-1.0000" Z="0.0000"/>
                </YAxis>
            </Location>
            <Beam Length="9256.0000" SectionYOffset="-275.0000" SectionYReference="BOTTOM">
                <SectionName>PHI550-1015.8-14-16*400</SectionName>
                <FittingPlane Id="ID5AED192C-0000-AB4F-3135-323534393037">
                    <Location>
                        <Origin>
                            <Vector3D X="9268.6089" Y="155.0832" Z="0.0000"/>
                        </Origin>
                        <XAxis>
                            <Vector3D X="0.0000" Y="0.0000" Z="1.0000"/>
                        </XAxis>
                        <YAxis>
                            <Vector3D X="0.0685" Y="0.9976" Z="0.0000"/>
                        </YAxis>
                    </Location>
                </FittingPlane>
            </Beam>
            <BooleanPart BooleanOperation="SUBTRACT">
                <Part Id="ID5AED192C-0000-AB53-3135-323534393037">
                    <Material>ANTIMATERIAL</Material>
                    <Name>CUTPART</Name>
                    <Location>
                        <Origin>
                            <Vector3D X="0.0000" Y="57850.0000" Z="7816.3327"/>
                        </Origin>
                        <XAxis>
                            <Vector3D X="0.0000" Y="-1.0000" Z="0.0000"/>
                        </XAxis>
                        <YAxis>
                            <Vector3D X="0.0000" Y="0.0000" Z="1.0000"/>
                        </YAxis>
                    </Location>
                    <ContourPlate Thickness="405.0000">
                        <Polygon>
                            <Vertex>
                                <Vector3D X="0.0000" Y="0.0000" Z="0.0000"/>
                            </Vertex>
                            <Vertex>
                                <Vector3D X="50.0000" Y="0.0000" Z="0.0000"/>
                            </Vertex>
                            <Vertex>
                                <Vector3D X="92.6604" Y="1520.6351" Z="0.0000"/>
                            </Vertex>
                            <Vertex>
                                <Vector3D X="0.0000" Y="1520.6351" Z="0.0000"/>
                            </Vertex>
                        </Polygon>
                    </ContourPlate>
                </Part>
            </BooleanPart>
        </Part>
        <Part Id="ID5AED192C-0000-ADC0-3135-323534393037" Class="5" PartNumber="归属构件编号：    2GZ-21
截面规格：        PHI550-1015.8
构件重量(kg):         2417
构件表面积：         40.90
构件长度（mm）：     9710
零件编号：        2H-1
零件材质：        Q345B
零件板材长度：       9287
构件ID号：     ID5AED192C-0000-AB4D-3135-323534393037
零件板材厚度：         941
零件重量：            1612" PartNumberSerie="1" PartNumberPrefix="2B-">
            <Location>
                <Origin>
                    <Vector3D X="0.0000" Y="59000.0000" Z="44.0000"/>
                </Origin>
                <XAxis>
                    <Vector3D X="0.0000" Y="-1.0000" Z="0.0000"/>
                </XAxis>
                <YAxis>
                    <Vector3D X="-1.0000" Y="0.0000" Z="0.0000"/>
                </YAxis>
            </Location>
            <Beam Length="1000.0000" SectionZReference="FRONT">
                <SectionName>PL44*700</SectionName>
            </Beam>
        </Part>
        <Part Id="ID5AED192C-0000-ADB1-3135-323534393037" Class="4" PartNumber="归属构件编号：    2GZ-21
截面规格：        PHI550-1015.8
构件重量(kg):         2417
构件表面积：         40.90
构件长度（mm）：     9710
零件编号：        2H-1
零件材质：        Q345B
零件板材长度：       9287
构件ID号：     ID5AED192C-0000-AB4D-3135-323534393037
零件板材厚度：         941
零件重量：            1612" PartNumberSerie="1" PartNumberPrefix="2B-">
            <Location>
                <Origin>
                    <Vector3D X="0.0000" Y="58766.1235" Z="9281.7184"/>
                </Origin>
                <XAxis>
                    <Vector3D X="0.0000" Y="-0.9976" Z="0.0685"/>
                </XAxis>
                <YAxis>
                    <Vector3D X="1.0000" Y="0.0000" Z="0.0000"/>
                </YAxis>
            </Location>
            <Beam Length="917.1799" SectionZReference="BACK">
                <SectionName>PL14*400</SectionName>
            </Beam>
        </Part>
        <Part Id="ID5AED192C-0000-B3AB-3135-323534393037" Class="1" PartNumber="归属构件编号：    2GZ-21
截面规格：        PHI550-1015.8
构件重量(kg):         2417
构件表面积：         40.90
构件长度（mm）：     9710
零件编号：        2H-1
零件材质：        Q345B
零件板材长度：       9287
构件ID号：     ID5AED192C-0000-AB4D-3135-323534393037
零件板材厚度：         941
零件重量：            1612" PartNumberSerie="1" PartNumberPrefix="2B-">
            <Location>
                <Origin>
                    <Vector3D X="0.0000" Y="57799.9957" Z="7816.3327"/>
                </Origin>
                <XAxis>
                    <Vector3D X="0.0000" Y="-0.0000" Z="1.0000"/>
                </XAxis>
                <YAxis>
                    <Vector3D X="-1.0000" Y="0.0000" Z="0.0000"/>
                </YAxis>
            </Location>
            <Beam Length="1659.9998" SectionZOffset="25.0000" SectionZReference="BACK">
                <SectionName>PL25*400</SectionName>
            </Beam>
            <BooleanPart BooleanOperation="SUBTRACT">
                <Part Id="ID5AF6939C-0000-0800-3135-323631303931">
                    <Material>ANTIMATERIAL</Material>
                    <Name>CUTPART</Name>
                    <Location>
                        <Origin>
                            <Vector3D X="0.0000" Y="57825.0000" Z="7816.3327"/>
                        </Origin>
                        <XAxis>
                            <Vector3D X="0.0000" Y="-0.0000" Z="1.0000"/>
                        </XAxis>
                        <YAxis>
                            <Vector3D X="0.0000" Y="1.0000" Z="0.0000"/>
                        </YAxis>
                    </Location>
                    <ContourPlate Thickness="405.0000">
                        <Polygon>
                            <Vertex>
                                <Vector3D X="0.0000" Y="0.0000" Z="0.0000"/>
                            </Vertex>
                            <Vertex>
                                <Vector3D X="100.0000" Y="0.0000" Z="0.0000"/>
                            </Vertex>
                            <Vertex>
                                <Vector3D X="0.0000" Y="8.8642" Z="0.0000"/>
                            </Vertex>
                        </Polygon>
                    </ContourPlate>
                </Part>
            </BooleanPart>
        </Part>
        <Part Id="ID5AEFA753-0000-0545-3135-323536363034" Class="1" PartNumber="归属构件编号：    2GZ-21
截面规格：        PHI550-1015.8
构件重量(kg):         2417
构件表面积：         40.90
构件长度（mm）：     9710
零件编号：        2H-1
零件材质：        Q345B
零件板材长度：       9287
构件ID号：     ID5AED192C-0000-AB4D-3135-323534393037
零件板材厚度：         941
零件重量：            1612" PartNumberSerie="1" PartNumberPrefix="2B-">
            <Location>
                <Origin>
                    <Vector3D X="266.0000" Y="58500.0000" Z="9284.9300"/>
                </Origin>
                <XAxis>
                    <Vector3D X="-1.0000" Y="0.0000" Z="0.0000"/>
                </XAxis>
                <YAxis>
                    <Vector3D X="0.0000" Y="0.0000" Z="-1.0000"/>
                </YAxis>
            </Location>
            <ContourPlate Thickness="10.0000" PlateZOffset="-10.0000">
                <Polygon>
                    <Vertex>
                        <Vector3D X="0.0000" Y="0.0000" Z="0.0000"/>
                    </Vertex>
                    <Vertex ChamferDim1="25.0000" ChamferDim2="25.0000" ChamferType="BEVEL">
                        <Vector3D X="259.0000" Y="0.0000" Z="0.0000"/>
                    </Vertex>
                    <Vertex ChamferDim1="25.0000" ChamferDim2="25.0000" ChamferType="BEVEL">
                        <Vector3D X="259.0000" Y="1224.5100" Z="0.0000"/>
                    </Vertex>
                    <Vertex>
                        <Vector3D X="74.0000" Y="1224.5100" Z="0.0000"/>
                    </Vertex>
                    <Vertex>
                        <Vector3D X="-33.6299" Y="577.8695" Z="0.0000"/>
                    </Vertex>
                    <Vertex>
                        <Vector3D X="-130.2871" Y="358.1939" Z="0.0000"/>
                    </Vertex>
                    <Vertex>
                        <Vector3D X="0.0000" Y="234.9300" Z="0.0000"/>
                    </Vertex>
                </Polygon>
            </ContourPlate>
        </Part>
    </Structure>
</XsteelModel>