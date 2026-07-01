
APP_NAME         	:=  FlintApp
KTC                 :=  kotlinc
JAR					:=  jar

MAIN_CLASS			:=  MainKt
LIBS_DIR			:=  ../../../lib
SRC_DIR  			:=  src
OUT_DIR          	:=  bin

LIBS				:=  $(LIBS_DIR)/flint.net.jar;$(LIBS_DIR)/flint.io.jar;$(LIBS_DIR)/flint.drawing.jar
JAVA_BASE			:=  $(LIBS_DIR)/java.base.jar
JFLAGS              :=  -Xstring-concat=inline -no-jdk -Xmodule-path=$(JAVA_BASE) -cp "$(LIBS)"

SOURCES 			:=  $(shell find $(SRC_DIR) -name "*.kt")
JAR_DIR				:=  $(OUT_DIR)/jar
BUILD_DIR			:=  $(OUT_DIR)/build
CLASSES 			:=  $(SOURCES:$(SRC_DIR)/%.kt=$(BUILD_DIR)/%.class)
JAR_OUT				:=  $(JAR_DIR)/$(APP_NAME).jar

all: $(JAR_OUT)

$(BUILD_DIR)/%.class: $(SRC_DIR)/%.kt Makefile
	@echo Compiling $<
	@$(KTC) $(JFLAGS) -d $(BUILD_DIR) $<

$(JAR_OUT): $(CLASSES) Makefile
	@echo Creating $@
	@$(JAR) c0fe $@ $(MAIN_CLASS) -C $(BUILD_DIR) "."

clean:
	@rm -rf $(OUT_DIR)
	@echo Clean complete
