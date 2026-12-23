name: build
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: git clone --depth 1 https://github.com/jmpews/Dobby

      - run: |
          cat > CMakeLists.txt <<'EOF'
          cmake_minimum_required(VERSION 3.18)
          project(noomimod C CXX ASM)
          set(CMAKE_CXX_STANDARD 17)
          add_subdirectory(Dobby)
          add_library(noomimod SHARED main.cpp)
          target_include_directories(noomimod PRIVATE Dobby/include)
          target_link_libraries(noomimod dobby_static log dl)
          EOF

          cat > main.cpp <<'EOF'
          #include <android/log.h>
          #include <dlfcn.h>
          #include <pthread.h>
          #include <unistd.h>
          #include <cstddef>
          #include <vector>
          #include "dobby.h"

          #define LOG(...) __android_log_print(ANDROID_LOG_INFO, "NoomiMod", __VA_ARGS__)
          #define API(ret, name, ...) static ret (*name)(__VA_ARGS__);
          API(void*, il2cpp_domain_get)
          API(void*, il2cpp_thread_attach, void*)
          API(void**, il2cpp_domain_get_assemblies, void*, size_t*)
          API(void*, il2cpp_assembly_get_image, void*)
          API(void*, il2cpp_class_from_name, void*, const char*, const char*)
          API(void*, il2cpp_class_get_method_from_name, void*, const char*, int)
          API(void*, il2cpp_class_get_type, void*)
          API(void*, il2cpp_type_get_object, void*)
          API(void*, il2cpp_runtime_invoke, void*, void*, void**, void**)
          API(void*, il2cpp_object_unbox, void*)

          struct Vec3 { float x, y, z; };
          struct Quat { float x, y, z, w; };
          struct Array { void* klass; void* monitor; void* bounds; size_t length; void* items[1]; };
          struct State { void* body; Vec3 pos; Quat rot; Vec3 vel; Vec3 ang; };

          static void* findClass(const char* ns, const char* name) {
              size_t n = 0;
              void** list = il2cpp_domain_get_assemblies(il2cpp_domain_get(), &n);
              for (size_t i = 0; i < n; i++) {
                  void* c = il2cpp_class_from_name(il2cpp_assembly_get_image(list[i]), ns, name);
                  if (c) return c;
              }
              return nullptr;
          }
          static void* method(void* k, const char* name, int argc) {
              return k ? il2cpp_class_get_method_from_name(k, name, argc) : nullptr;
          }
          static void* call(void* m, void* obj, void* arg = nullptr) {
              if (!m) return nullptr;
              void* args[1] = { arg };
              void* exc = nullptr;
              void* res = il2cpp_runtime_invoke(m, obj, arg ? args : nullptr, &exc);
              return exc ? nullptr : res;
          }
          template <class T> static bool get(void* m, void* obj, T& out) {
              void* boxed = call(m, obj);
              if (!boxed) return false;
              out = *static_cast<T*>(il2cpp_object_unbox(boxed));
              return true;
          }

          static void *rbType, *findAll, *getPos, *setPos, *getRot, *setRot,
                      *getVel, *setVel, *getAng, *setAng, *getGrav, *setGrav, *touchCount;
          static std::vector<State> saved;

          static void save() {
              Array* a = static_cast<Array*>(call(findAll, nullptr, rbType));
              if (!a) return;
              saved.clear();
              for (size_t i = 0; i < a->length; i++) {
                  State s{};
                  s.body = a->items[i];
                  if (get(getPos, s.body, s.pos) && get(getRot, s.body, s.rot) &&
                      get(getVel, s.body, s.vel) && get(getAng, s.body, s.ang))
                      saved.push_back(s);
              }
              LOG("saved %zu bodies", saved.size());
          }
          static void load() {
              Array* a = static_cast<Array*>(call(findAll, nullptr, rbType));
              if (!a) return;
              for (auto& s : saved)
                  for (size_t i = 0; i < a->length; i++) {
                      if (a->items[i] != s.body) continue;
                      call(setPos, s.body, &s.pos);
                      call(setRot, s.body, &s.rot);
                      call(setVel, s.body, &s.vel);
                      call(setAng, s.body, &s.ang);
                      break;
                  }
          }
          static void cycleGravity() {
              static Vec3 base{};
              static bool haveBase = false;
              static int mode = 0;
              if (!haveBase) haveBase = get(getGrav, nullptr, base);
              if (!haveBase) return;
              const float k[] = {1.0f, 0.5f, 1.5f};
              mode = (mode + 1) % 3;
              Vec3 g{base.x * k[mode], base.y * k[mode], base.z * k[mode]};
              call(setGrav, nullptr, &g);
          }

          static void (*origUpdate)(void*, const void*);
          static void hookedUpdate(void* self, const void* info) {
              origUpdate(self, info);
              static int peak = 0;
              int n = 0;
              if (!get(touchCount, nullptr, n)) return;
              if (n > peak) peak = n;
              if (n != 0) return;
              if (peak == 3) save();
              else if (peak == 4) load();
              else if (peak == 5) cycleGravity();
              peak = 0;
          }

          static void* init(void*) {
              void* lib = nullptr;
              while (!(lib = dlopen("libil2cpp.so", RTLD_NOLOAD | RTLD_NOW))) usleep(200000);
              sleep(5);
          #define LOAD(n) n = reinterpret_cast<decltype(n)>(dlsym(lib, #n)); \
              if (!n) { LOG("no symbol %s", #n); return nullptr; }
              LOAD(il2cpp_domain_get) LOAD(il2cpp_thread_attach)
              LOAD(il2cpp_domain_get_assemblies) LOAD(il2cpp_assembly_get_image)
              LOAD(il2cpp_class_from_name) LOAD(il2cpp_class_get_method_from_name)
              LOAD(il2cpp_class_get_type) LOAD(il2cpp_type_get_object)
              LOAD(il2cpp_runtime_invoke) LOAD(il2cpp_object_unbox)
              il2cpp_thread_attach(il2cpp_domain_get());

              void* rb      = findClass("UnityEngine", "Rigidbody");
              void* res     = findClass("UnityEngine", "Resources");
              void* physics = findClass("UnityEngine", "Physics");
              void* input   = findClass("UnityEngine", "Input");
              void* events  = findClass("UnityEngine.EventSystems", "EventSystem");
              if (!rb || !res || !physics || !input || !events) { LOG("class not found"); return nullptr; }

              rbType  = il2cpp_type_get_object(il2cpp_class_get_type(rb));
              findAll = method(res, "FindObjectsOfTypeAll", 1);
              getPos = method(rb, "get_position", 0);  setPos = method(rb, "set_position", 1);
              getRot = method(rb, "get_rotation", 0);  setRot = method(rb, "set_rotation", 1);
              getVel = method(rb, "get_velocity", 0);  setVel = method(rb, "set_velocity", 1);
              if (!getVel || !setVel) {
                  getVel = method(rb, "get_linearVelocity", 0);
                  setVel = method(rb, "set_linearVelocity", 1);
              }
              getAng = method(rb, "get_angularVelocity", 0);
              setAng = method(rb, "set_angularVelocity", 1);
              getGrav = method(physics, "get_gravity", 0);
              setGrav = method(physics, "set_gravity", 1);
              touchCount = method(input, "get_touchCount", 0);

              void* update = method(events, "Update", 0);
              if (!update) { LOG("no Update"); return nullptr; }
              void* target = *static_cast<void**>(update);
              DobbyHook(target, reinterpret_cast<dobby_dummy_func_t>(hookedUpdate),
                        reinterpret_cast<dobby_dummy_func_t*>(&origUpdate));
              LOG("ready");
              return nullptr;
          }

          __attribute__((constructor)) static void start() {
              pthread_t t;
              pthread_create(&t, nullptr, init, nullptr);
              pthread_detach(t);
          }
          EOF

      - run: |
          cmake -B build \
            -DCMAKE_TOOLCHAIN_FILE=$ANDROID_NDK_LATEST_HOME/build/cmake/android.toolchain.cmake \
            -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-24 \
            -DCMAKE_POLICY_VERSION_MINIMUM=3.5 -DCMAKE_BUILD_TYPE=Release
          cmake --build build --target noomimod -j4

      - uses: actions/upload-artifact@v4
        with:
          name: libnoomimod
          path: build/libnoomimod.so
