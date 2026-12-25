CXX = g++
CXXFLAGS = -std=c++17 -Wall -Wextra
LDFLAGS = -lglfw -lvulkan

TARGET = vulkan_app
SRC = src/main.cpp

SHADER_COMPILER = glslc

VERT_SHADER = shaders/triangle.vert
FRAG_SHADER = shaders/triangle.frag

VERT_SPV = shaders/triangle.vert.spv
FRAG_SPV = shaders/triangle.frag.spv

all: shaders $(TARGET)

shaders: $(VERT_SPV) $(FRAG_SPV)

$(VERT_SPV): $(VERT_SHADER)
	$(SHADER_COMPILER) $< -o $@

$(FRAG_SPV): $(FRAG_SHADER)
	$(SHADER_COMPILER) $< -o $@

$(TARGET): $(SRC)
	$(CXX) $(CXXFLAGS) $< -o $@ $(LDFLAGS)

run: all
	./$(TARGET)

clean:
	rm -f $(TARGET) $(VERT_SPV) $(FRAG_SPV)

.PHONY: all shaders run clean