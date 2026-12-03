project(lisaqml LANGUAGES CXX)

include(${IMTCOREDIR}/Config/CMake/WebCompiler.cmake)
include(${ACFDIR}/Config/CMake/StaticConfig.cmake)

set(buildwebdir ${BUILDDIR}/Lisa/AuxInclude/Web)

# copy lisa qml from to
list(APPEND webdirs ${LISADIR}/Include/lisaqml/Qml)
list(APPEND webdirs ${buildwebdir}/src)

list(APPEND webdirs ${LISADIR}/Include/lisaqml/Resources/html)
list(APPEND webdirs ${buildwebdir}/Resources)

# copy base qml sources from to
list(APPEND webdirs ${PROJECT_SOURCE_DIR}/../../../Impl/LisaLoc/Translations)
list(APPEND webdirs ${buildwebdir}/Resources/Translations)

getImtCoreQmlWebDirs(webdirs "${buildwebdir}")

if(DEFINED WEB_COMPILE AND WEB_COMPILE)
	set(resname "lisa")
	set(inputjs "${LISADIR}/Include/lisaqml/lisa.json")
	set(appicon "../Icons/LisaIcon.svg")
	set(dataroot "/Lisa/Views/")
	set(startqml "${LISADIR}/Include/lisaqml/Qml/LisaWeb.qml")
	jq_compile_web("${webdirs}", "${buildwebdir}", "${resname}", "${inputjs}", "${appicon}", "${dataroot}", "${startqml}")
endif()

