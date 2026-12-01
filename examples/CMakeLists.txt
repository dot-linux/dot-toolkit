add_executable(dot-toolkit-demo
    demo/main.cpp
)

target_link_libraries(dot-toolkit-demo PRIVATE dot-toolkit)

add_executable(dot-toolkit-gallery
    gallery/main.cpp
)

target_link_libraries(dot-toolkit-gallery PRIVATE dot-toolkit)
