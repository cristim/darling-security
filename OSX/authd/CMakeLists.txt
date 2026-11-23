project(authd)

add_darling_executable(authd
	agent.c
	authdb.c
	authitems.c
	authtoken.c
	authutilities.c
	ccaudit.c
	connection.c
	crc.c
	credential.c
	engine.c
	main.c
	mechanism.c
	object.c
	process.c
	rule.c
	server.c
	session.c
)
target_compile_options(authd PRIVATE
	-fobjc-arc
	# the Xcode project builds authd with this prefix header
	-include ${CMAKE_CURRENT_SOURCE_DIR}/security.auth-Prefix.pch
)

target_link_libraries(authd
	Foundation
	sqlite3
	bsm.0
	Security
	CoreFoundation
	IOKit
	# coreauthd_client and ctkloginhelper are not linked: the LocalAuthentication
	# sheet paths that need them are compiled out under DARLING in engine.c.
	# PreloginUserDb.m is not built (needs APFS, DiskManagement, libaks_filevault);
	# server.c carries DARLING stand-ins for its three entry points.

	# implied dependencies
	system
)

# xpc_main() requires an XPC service bundle with an Info.plist, so authd is
# installed as authd.xpc and started from the com.apple.authd launchd plist.
set(AUTHD_XPC_DIR libexec/darling/System/Library/Frameworks/Security.framework/Versions/A/XPCServices/authd.xpc/Contents)
install(TARGETS authd DESTINATION ${AUTHD_XPC_DIR}/MacOS)
install(FILES darling/Info.plist DESTINATION ${AUTHD_XPC_DIR})
install(FILES darling/com.apple.authd.plist DESTINATION libexec/darling/System/Library/LaunchAgents)
install(FILES authorization.plist DESTINATION libexec/darling/System/Library/Security)
install(FILES com.apple.authd DESTINATION libexec/darling/private/etc/asl)
