Recent versions of gem5 can make use of libprotoc and libprotobuf.  However, the compilation for these libraries appears to be broken.  When compiling HAsim targets, you may encounter errors like:


    g++ -o sw/obj/cpu0_alpha_inorder_exe_lim_logs_sw.exe "-g -O2 " -Wl,--export-dynamic -Wl,--whole-archive /home/kfleming/hasim/src/hasim-alpha/platform/m5/build/ALPHA/libgem5_opt.a -Wl,--no-whole-archive -Wl,-rpath=/usr/lib sw/obj/cpu0_alpha_inorder_exe_lim_logs_wrapper.o /usr/lib/libtbb.so /home/kfleming/hasim/src/hasim-alpha/platform/m5/build/libelf/libelf.a /home/kfleming/hasim/src/hasim-alpha/platform/m5/build/gzstream/libgzstream.a /usr/lib/libasim.a /home/kfleming/hasim/src/hasim-alpha/platform/m5/build/libfdt/libfdt.a /usr/lib/libtbb.so /home/kfleming/hasim/src/hasim-alpha/platform/m5/build/libelf/libelf.a /home/kfleming/hasim/src/hasim-alpha/platform/m5/build/gzstream/libgzstream.a /usr/lib/libasim.a /home/kfleming/hasim/src/hasim-alpha/platform/m5/build/libfdt/libfdt.a -Lsw/obj -Lsw/model -L/usr/lib -L. -lcpu0_alpha_inorder_exe_lim_logs -lz -lpython2.7 -lutil -lrt -ldl -lgthread-2.0 -lglib-2.0 -lpthread -ltbb -lcpu0_alpha_inorder_exe_lim_logs
    /home/kfleming/hasim/src/hasim-alpha/platform/m5/build/ALPHA/libgem5_opt.a(init.o): In function `m5Main(int, char**)':
    /home/kfleming/hasim/src/hasim-alpha/platform/m5/build/ALPHA/sim/init.cc:288: undefined reference to  `google::protobuf::internal::VerifyVersion(int, int, char const*)'
    /home/kfleming/hasim/src/hasim-alpha/platform/m5/build/ALPHA/sim/init.cc:317: undefined reference to `google::protobuf::ShutdownProtobufLibrary()'
    /home/kfleming/hasim/src/hasim-alpha/platform/m5/build/ALPHA/libgem5_opt.a(comm_monitor.o): In function `Message::PacketHeader::set_obj_id(std::string const&)':
    /home/kfleming/hasim/src/hasim-alpha/platform/m5/build/ALPHA/proto/packet.pb.h:306: undefined reference to `google::protobuf::internal::kEmptyString'
    /home/kfleming/hasim/src/hasim-alpha/platform/m5/build/ALPHA/libgem5_opt.a(protoio.o): In function `ProtoOutputStream::write(google::protobuf::Message const&)':
    /home/kfleming/hasim/src/hasim-alpha/platform/m5/build/ALPHA/proto/protoio.cc:88: undefined reference to `google::protobuf::io::CodedOutputStream::CodedOutputStream(google::protobuf::io::ZeroCopyOutputStream*)'
    /home/kfleming/hasim/src/hasim-alpha/platform/m5/build/ALPHA/proto/protoio.cc:91: undefined reference to `google::protobuf::io::CodedOutputStream::WriteVarint32(unsigned int)'
    /home/kfleming/hasim/src/hasim-alpha/platform/m5/build/ALPHA/proto/protoio.cc:94: undefined reference to `google::protobuf::io::CodedOutputStream::~CodedOutputStream()'
    /home/kfleming/hasim/src/hasim-alpha/platform/m5/build/ALPHA/proto/protoio.cc:94: undefined reference to `google::protobuf::io::CodedOutputStream::~CodedOutputStream()'
    /home/kfleming/hasim/src/hasim-alpha/platform/m5/build/ALPHA/libgem5_opt.a(protoio.o): In function `ProtoInputStream::createStreams()':
    /home/kfleming/hasim/src/hasim-alpha/platform/m5/build/ALPHA/proto/protoio.cc:127: undefined reference to `google::protobuf::io::IstreamInputStream::IstreamInputStream(std::istream*, int)'



The solution to these problems is, unfortunately, to purge libprotoc from your system. You can do this with:

    sudo apt-get remove libprotobuf-dev
    sudo apt-get remove libprotoc-dev


You'll then need to rebuild m5 and hasim targets.  You can do this with 

    awb-shell clean package all
    awb-shell configure package all
    awb-shell build package all 

