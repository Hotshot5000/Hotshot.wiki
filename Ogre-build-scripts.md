Make sure for iOS to disable everything related to OpenGL

If you get error:
CoreVideo/CVOpenGLESTexture.h not found

#if __has_include(<OpenGLES/gltypes.h>) #include <CoreVideo/CVOpenGLESTexture.h> #include <CoreVideo/CVOpenGLESTextureCache.h> #endif

cmake -D OGRE_CONFIG_THREAD_PROVIDER=0 \
-D OGRE_CONFIG_THREADS=0 \
-D OGRE_BUILD_COMPONENT_SCENE_FORMAT=0 \
-D OGRE_BUILD_SAMPLES2=0 \
-D OGRE_BUILD_TESTS=0 \
-D OGRE_BUILD_RENDERSYSTEM_GL3PLUS=0 \
-D OGRE_BUILD_LIBS_AS_FRAMEWORKS=0 \
-D OGRE_STATIC=1 \
-D OGRE_BUILD_PLATFORM_APPLE_IOS=1 \
-D OPENGL_GLU_INCLUDE_DIR="" \
-D OPENGL_INCLUDE_DIR="" \
-D OPENGL_gl_LIBRARY="" \
-D OPENGL_glu_LIBRARY="" \
-G Xcode ../