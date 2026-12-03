project(lisaqml LANGUAGES CXX)

include(${IMTCOREDIR}/Config/CMake/WebCompiler.cmake)
include(${ACFDIR}/Config/CMake/StaticConfig.cmake)

set(buildwebdir ${BUILDDIR}/Lisa/AuxInclude/Web)

if(DEFINED WEB_COMPILE AND WEB_COMPILE)
	set(resname "lisa")
	set(inputjs "${LISADIR}/Include/lisaqml/lisa.json")
	set(appicon "../Icons/LisaIcon.svg")
	set(dataroot "/Lisa/Views/")
	set(startqml "${LISADIR}/Include/lisaqml/Qml/LisaWeb.qml")
	set(jqmltranslationdirs "${LISADIR}/Impl/LisaLoc/Translations")
	jq_compile_web()
endif()

