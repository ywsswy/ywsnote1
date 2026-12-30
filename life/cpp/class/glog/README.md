#include <glog/logging.h>

google::InitGoogleLogging(argv[0]);

FLAGS_logbufsecs = 0;  // 设置日志实时刷新，不写缓冲区

内行日志输出有长度限制（写死的30000）