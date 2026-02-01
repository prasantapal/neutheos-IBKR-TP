cmake_minimum_required(VERSION 4.2)

project(twsapi CXX)
#file(GLOB SOURCES "*.cpp")
file(GLOB SOURCES "./*.cpp" )
file(GLOB HEADERS "*.h")
#file(GLOB HEADERS "./protobufUnix/*.h")
#file(GLOB SOURCES "./protobufUnix/OrderCondition.pb.cc")
set(twsapi_VERSION 9.79.02)
set(HOME $ENV{HOME})
message(${HOME})


set(CMAKE_VERBOSE_MAKEFILE ON) #Lets be a bit verbose to see everything that is happening
set(CMAKE_CXX_STANDARD 17) #set the standard
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS ON)
set(CMAKE_VERBOSE_MAKEFILE ON)

message(${SOURCES})

include_directories(twsapi ./protobufUnix /usr/local/include ${HOME}/softwares/lib/protobuf/src )
#add_library(twsapi SHARED ${SOURCES} /usr/local/lib/libprotoc.dylib /usr/local/lib/libprotobuf.dylib /usr/local/lib/libtws_cpp_api.a )
# On Windows (including MinGW), link against Winsock 2
if( WIN32 )
  target_link_libraries( twsapi
    PUBLIC
    ws2_32
  )
endif()
if( MSVC )
  target_compile_options( twsapi PRIVATE /W3 )
else()
  #  target_compile_options( twsapi PRIVATE -Wall -Wextra -pedantic -Wno-unused-parameter /usr/local/lib/libprotobuf.a /usr/local/lib/libprotoc.a  /usr/local/lib/libprotobuf-lite.23.dylib /usr/local/lib/libprotobuf.23.dylib) 
endif()

set(CMAKE_CXX_FLAGS "-ansi -pedantic -Wall -Wextra -Weffc++ ")

add_executable (twsapi  
  main.cpp
ContractCondition.cpp
Decimal.cpp
DefaultEWrapper.cpp
EClient.cpp
EClientSocket.cpp
EClientUtils.cpp
EDecoder.cpp
EDecoderUtils.cpp
EMessage.cpp
EMutex.cpp
EOrderDecoder.cpp
EReader.cpp
EReaderOSSignal.cpp
ESocket.cpp
ExecutionCondition.cpp
MarginCondition.cpp
OperatorCondition.cpp
OrderCondition.cpp
PercentChangeCondition.cpp
PriceCondition.cpp
SoftDollarTier.cpp
StdAfx.cpp
TimeCondition.cpp
Utils.cpp
VolumeCondition.cpp
./protobufUnix/CancelOrderRequest.pb.cc
./protobufUnix/ComboLeg.pb.cc
./protobufUnix/Contract.pb.cc
./protobufUnix/DeltaNeutralContract.pb.cc
./protobufUnix/ErrorMessage.pb.cc
./protobufUnix/Execution.pb.cc
./protobufUnix/ExecutionDetails.pb.cc
./protobufUnix/ExecutionDetailsEnd.pb.cc
./protobufUnix/ExecutionFilter.pb.cc
./protobufUnix/ExecutionRequest.pb.cc
./protobufUnix/GlobalCancelRequest.pb.cc
./protobufUnix/OpenOrder.pb.cc
./protobufUnix/OpenOrdersEnd.pb.cc
./protobufUnix/Order.pb.cc
./protobufUnix/OrderAllocation.pb.cc
./protobufUnix/OrderCancel.pb.cc
./protobufUnix/OrderCondition.pb.cc
./protobufUnix/OrderState.pb.cc
./protobufUnix/OrderStatus.pb.cc
./protobufUnix/PlaceOrderRequest.pb.cc
./protobufUnix/SoftDollarTier.pb.cc
/usr/local/lib/libprotoc.a 
/usr/local/lib/libprotobuf.a
)
target_link_libraries(twsapi /usr/local/lib/libprotoc.a /usr/local/lib/libprotobuf.a /usr/local/lib/libbid.a )

#set_target_properties(twsapi
#    PROPERTIES
#    PREFIX "lib"
#    DEBUG_POSTFIX "d"
#    LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lib"
#    PUBLIC_HEADER "${HEADERS}"
#)
#install(TARGETS twsapi EXPORT twsapi-targets PUBLIC_HEADER DESTINATION include/twsapi LIBRARY DESTINATION lib)
