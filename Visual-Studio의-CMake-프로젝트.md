# Visual Studio의 CMake 프로젝트

**상세내용 아래링크 참고**
[Visual Studio의 CMake 프로젝트](https://docs.microsoft.com/ko-kr/cpp/build/cmake-projects-in-visual-studio?view=msvc-150)

CEF 프로젝트 개발시에 cef 원본 빌드 하기 위해서 필요정보
CMake, CMake tools 확장팩 필요

**Visual Studio code에서 CMake 사용하기 위한 확장팩**

아래 사이트 기능 정의
* [CMake Tools](https://github.com/microsoft/vscode-cmake-tools)
* [CMake kits](https://github.com/microsoft/vscode-cmake-tools/blob/develop/docs/kits.md)

visual studio 관련 개발 종류 나열
아래 패스에 **cmake-tools-kits.json** 파일이 정의됨
```sh
C:\Users\XXX\AppData\Local\CMakeTools\cmake-tools-kits.json
```

```sh
[
  {
    "name": "Visual Studio Build Tools 2017 Release - amd64",
    "visualStudio": "58494edf",
    "visualStudioArchitecture": "x64",
    "preferredGenerator": {
      "name": "Visual Studio 15 2017",
      "platform": "x64",
      "toolset": "host=x64"
    }
  },
  {
    "name": "Visual Studio Build Tools 2017 Release - amd64_x86",
    "visualStudio": "58494edf",
    "visualStudioArchitecture": "x64",
    "preferredGenerator": {
      "name": "Visual Studio 15 2017",
      "platform": "win32",
      "toolset": "host=x64"
    }
  },
  {
    "name": "Visual Studio Build Tools 2017 Release - x86",
    "visualStudio": "58494edf",
    "visualStudioArchitecture": "x86",
    "preferredGenerator": {
      "name": "Visual Studio 15 2017",
      "platform": "win32",
      "toolset": "host=x86"
    }
  },
  {
    "name": "Visual Studio Build Tools 2017 Release - x86_amd64",
    "visualStudio": "58494edf",
    "visualStudioArchitecture": "x86",
    "preferredGenerator": {
      "name": "Visual Studio 15 2017",
      "platform": "x64",
      "toolset": "host=x86"
    }
  },
  {
    "name": "Visual Studio Community 2017 Release - amd64",
    "visualStudio": "c62455dc",
    "visualStudioArchitecture": "x64",
    "preferredGenerator": {
      "name": "Visual Studio 15 2017",
      "platform": "x64",
      "toolset": "host=x64"
    }
  },
  {
    "name": "Visual Studio Community 2017 Release - amd64_arm",
    "visualStudio": "c62455dc",
    "visualStudioArchitecture": "x64",
    "preferredGenerator": {
      "name": "Visual Studio 15 2017",
      "platform": "arm",
      "toolset": "host=x64"
    }
  },
  {
    "name": "Visual Studio Community 2017 Release - amd64_arm64",
    "visualStudio": "c62455dc",
    "visualStudioArchitecture": "x64",
    "preferredGenerator": {
      "name": "Visual Studio 15 2017",
      "platform": "arm64",
      "toolset": "host=x64"
    }
  },
  {
    "name": "Visual Studio Community 2017 Release - amd64_x86",
    "visualStudio": "c62455dc",
    "visualStudioArchitecture": "x64",
    "preferredGenerator": {
      "name": "Visual Studio 15 2017",
      "platform": "win32",
      "toolset": "host=x64"
    }
  },
  {
    "name": "Visual Studio Community 2017 Release - x86",
    "visualStudio": "c62455dc",
    "visualStudioArchitecture": "x86",
    "preferredGenerator": {
      "name": "Visual Studio 15 2017",
      "platform": "win32",
      "toolset": "host=x86"
    }
  },
  {
    "name": "Visual Studio Community 2017 Release - x86_amd64",
    "visualStudio": "c62455dc",
    "visualStudioArchitecture": "x86",
    "preferredGenerator": {
      "name": "Visual Studio 15 2017",
      "platform": "x64",
      "toolset": "host=x86"
    }
  },
  {
    "name": "Visual Studio Community 2017 Release - x86_arm",
    "visualStudio": "c62455dc",
    "visualStudioArchitecture": "x86",
    "preferredGenerator": {
      "name": "Visual Studio 15 2017",
      "platform": "arm",
      "toolset": "host=x86"
    }
  },
  {
    "name": "Visual Studio Community 2017 Release - x86_arm64",
    "visualStudio": "c62455dc",
    "visualStudioArchitecture": "x86",
    "preferredGenerator": {
      "name": "Visual Studio 15 2017",
      "platform": "arm64",
      "toolset": "host=x86"
    }
  },
  {
    "name": "VisualStudio.11.0 - amd64",
    "visualStudio": "VisualStudio.11.0",
    "visualStudioArchitecture": "x64",
    "preferredGenerator": {
      "name": "Visual Studio 11 2012",
      "platform": "x64"
    }
  },
  {
    "name": "VisualStudio.11.0 - x86",
    "visualStudio": "VisualStudio.11.0",
    "visualStudioArchitecture": "x86",
    "preferredGenerator": {
      "name": "Visual Studio 11 2012",
      "platform": "win32"
    }
  },
  {
    "name": "VisualStudio.11.0 - x86_amd64",
    "visualStudio": "VisualStudio.11.0",
    "visualStudioArchitecture": "x86",
    "preferredGenerator": {
      "name": "Visual Studio 11 2012",
      "platform": "x64"
    }
  },
  {
    "name": "VisualStudio.12.0 - amd64",
    "visualStudio": "VisualStudio.12.0",
    "visualStudioArchitecture": "x64",
    "preferredGenerator": {
      "name": "Visual Studio 12 2013",
      "platform": "x64"
    }
  },
  {
    "name": "VisualStudio.12.0 - amd64_x86",
    "visualStudio": "VisualStudio.12.0",
    "visualStudioArchitecture": "x64",
    "preferredGenerator": {
      "name": "Visual Studio 12 2013",
      "platform": "win32"
    }
  },
  {
    "name": "VisualStudio.12.0 - x86",
    "visualStudio": "VisualStudio.12.0",
    "visualStudioArchitecture": "x86",
    "preferredGenerator": {
      "name": "Visual Studio 12 2013",
      "platform": "win32"
    }
  },
  {
    "name": "VisualStudio.12.0 - x86_amd64",
    "visualStudio": "VisualStudio.12.0",
    "visualStudioArchitecture": "x86",
    "preferredGenerator": {
      "name": "Visual Studio 12 2013",
      "platform": "x64"
    }
  },
  {
    "name": "VisualStudio.14.0 - amd64",
    "visualStudio": "VisualStudio.14.0",
    "visualStudioArchitecture": "x64",
    "preferredGenerator": {
      "name": "Visual Studio 14 2015",
      "platform": "x64"
    }
  },
  {
    "name": "VisualStudio.14.0 - amd64_x86",
    "visualStudio": "VisualStudio.14.0",
    "visualStudioArchitecture": "x64",
    "preferredGenerator": {
      "name": "Visual Studio 14 2015",
      "platform": "win32"
    }
  },
  {
    "name": "VisualStudio.14.0 - x86",
    "visualStudio": "VisualStudio.14.0",
    "visualStudioArchitecture": "x86",
    "preferredGenerator": {
      "name": "Visual Studio 14 2015",
      "platform": "win32"
    }
  },
  {
    "name": "VisualStudio.14.0 - x86_amd64",
    "visualStudio": "VisualStudio.14.0",
    "visualStudioArchitecture": "x86",
    "preferredGenerator": {
      "name": "Visual Studio 14 2015",
      "platform": "x64"
    }
  }
]
```