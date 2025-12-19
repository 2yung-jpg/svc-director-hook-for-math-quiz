#include <windows.h>
#include <cstdarg>
#include "MinHook.h"

#pragma comment(lib, "libMinHook.x86.lib")

// === Offsets ===
#define READ_LONG_OFFSET    0x2A9B0
#define READ_BYTE_OFFSET    0x2A8D0
#define READ_STRING_OFFSET  0x2AAB0
#define SVC_DIRECTOR_OFFSET 0x1ECF0

#define DRC_CMD_MESSAGE 10

// Function pointers
typedef void (*SVC_Director_Orig_t)();
typedef int  (*MSG_ReadByte_t)();
typedef char* (*MSG_ReadString_t)();
typedef int  (*MSG_ReadLong_t)();

SVC_Director_Orig_t SVC_Director_Orig = nullptr;
MSG_ReadByte_t MSG_ReadByte = nullptr;
MSG_ReadString_t MSG_ReadString = nullptr;
MSG_ReadLong_t MSG_ReadLong = nullptr;
int* MSG_ReadCount = nullptr;

bool dhudHookInstalled = false;

// Initialize function pointers
bool InitializePointers() {
	HMODULE hwModule = GetModuleHandle("hw.dll");
	if (!hwModule) {
		g_Engine.Con_Printf("[DHUD] Could not find hw.dll!\n");
		return false;
	}

	DWORD hwBase = (DWORD)hwModule;
	SVC_Director_Orig = (SVC_Director_Orig_t)(hwBase + SVC_DIRECTOR_OFFSET);
	MSG_ReadByte = (MSG_ReadByte_t)(hwBase + READ_BYTE_OFFSET);
	MSG_ReadString = (MSG_ReadString_t)(hwBase + READ_STRING_OFFSET);
	MSG_ReadLong = (MSG_ReadLong_t)(hwBase + READ_LONG_OFFSET);

	// ⚠ Unsafe placeholder, replace with proper pattern scan if possible
	DWORD readByteAddr = (DWORD)MSG_ReadByte;
	MSG_ReadCount = *(int**)(readByteAddr + 1);

	return SVC_Director_Orig && MSG_ReadByte && MSG_ReadCount;
}

int evaluateExpression(const char*& expr, bool& error);

void skipSpaces(const char*& expr) {
	while (*expr == ' ') expr++;
}

int parseFactor(const char*& expr, bool& error) {
	skipSpaces(expr);

	// Handle unary + and -
	int sign = 1;
	while (*expr == '+' || *expr == '-') {
		if (*expr == '-') sign = -sign;
		expr++;
		skipSpaces(expr);
	}

	// Handle parentheses
	if (*expr == '(') {
		expr++;
		int value = evaluateExpression(expr, error);
		skipSpaces(expr);
		if (*expr != ')') {
			g_Engine.Con_Printf("Error: Missing closing parenthesis!\n");
			error = true;
			return 0;
		}
		expr++;
		return value * sign;
	}

	// Parse number
	if (!isdigit(*expr)) {
		g_Engine.Con_Printf("Error: Expected number or '(' near '%c'\n", *expr);
		error = true;
		return 0;
	}

	int value = 0;
	while (isdigit(*expr)) {
		value = value * 10 + (*expr - '0');
		expr++;
	}

	return value * sign;
}

int parseTerm(const char*& expr, bool& error) {
	int value = parseFactor(expr, error);
	if (error) return 0;

	skipSpaces(expr);
	while (*expr == '*' || *expr == '/') {
		char op = *expr++;
		int rhs = parseFactor(expr, error);
		if (error) return 0;

		if (op == '*') value *= rhs;
		else {
			if (rhs == 0) {
				g_Engine.Con_Printf("Error: Division by zero!\n");
				error = true;
				return 0;
			}
			value /= rhs;
		}

		skipSpaces(expr);
	}
	return value;
}

int evaluateExpression(const char*& expr, bool& error) {
	int value = parseTerm(expr, error);
	if (error) return 0;

	skipSpaces(expr);
	while (*expr == '+' || *expr == '-') {
		char op = *expr++;
		int rhs = parseTerm(expr, error);
		if (error) return 0;

		if (op == '+') value += rhs;
		else value -= rhs;

		skipSpaces(expr);
	}
	return value;
}

// Function to clean math expression by removing = and ? characters
void cleanMathExpression(char* expression) {
	if (!expression) return;

	char* read = expression;
	char* write = expression;

	while (*read) {
		if (*read != '=' && *read != '?') {
			*write = *read;
			write++;
		}
		read++;
	}
	*write = '\0';
}

// Function to automatically evaluate math questions found in director messages
void evaluateMathQuestion(const char* mathQuestion) {
	if (!mathQuestion || !mathQuestion[0]) return;

	// Create a copy and clean it
	char cleanedExpression[256];
	strncpy(cleanedExpression, mathQuestion, sizeof(cleanedExpression) - 1);
	cleanedExpression[sizeof(cleanedExpression) - 1] = '\0';

	cleanMathExpression(cleanedExpression);

	g_Engine.Con_Printf("[MATH SOLVER] Original: %s\n", mathQuestion);
	g_Engine.Con_Printf("[MATH SOLVER] Cleaned: %s\n", cleanedExpression);
	g_Engine.Con_Printf("[MATH SOLVER] Evaluating...\n");

	bool error = false;
	const char* ptr = cleanedExpression;
	int result = evaluateExpression(ptr, error);

	skipSpaces(ptr);
	if (!error && *ptr != '\0') {
		g_Engine.Con_Printf("[MATH SOLVER] Error: Unexpected character near '%c' in '%s'\n", *ptr, ptr);
		return;
	}

	if (error) {
		g_Engine.Con_Printf("[MATH SOLVER] Evaluation failed\n");
		return;
	}

	// Print result in console
	g_Engine.Con_Printf("[MATH SOLVER] Result: %d\n", result);

	// Say result in chat
	char sayCommand[64];
	snprintf(sayCommand, sizeof(sayCommand), "say %d", result);
	g_Engine.pfnClientCmd(sayCommand);
}

// Manual calc command (your original function)
void calc(void) {
	int argc = g_Engine.Cmd_Argc();
	if (argc < 2) {
		g_Engine.Con_Printf("Usage: calc <expression>\n");
		g_Engine.Con_Printf("Example: calc -(2 + 3) * 4\n");
		return;
	}

	// Combine all arguments into a single expression
	char expression[256] = { 0 };
	for (int i = 1; i < argc; i++) {
		strcat(expression, g_Engine.Cmd_Argv(i));
		if (i < argc - 1) strcat(expression, " ");
	}

	bool error = false;
	const char* ptr = expression;
	int result = evaluateExpression(ptr, error);

	skipSpaces(ptr);
	if (!error && *ptr != '\0') {
		g_Engine.Con_Printf("Error: Unexpected character near '%c'\n", *ptr);
		return;
	}

	if (error) return;

	// Print result in console
	g_Engine.Con_Printf("Result: %d\n", result);

	// Say result in chat
	char sayCommand[64];
	snprintf(sayCommand, sizeof(sayCommand), "say %d", result);
	g_Engine.pfnClientCmd(sayCommand);
}

// Modified director hook that automatically evaluates math questions
void __stdcall SVC_Director_Hook() {
	if (!MSG_ReadCount || !MSG_ReadByte || !MSG_ReadString || !MSG_ReadLong)
		return;

	// Save current read count
	int savedReadCount = *MSG_ReadCount;

	// Read message size and command type
	int msgSize = MSG_ReadByte();
	int cmd = MSG_ReadByte();

	g_Engine.Con_Printf("[DEBUG] msgSize=%d cmd=%d\n", msgSize, cmd);

	if (msgSize > 0 && msgSize < 1024) {
		int afterCmdPos = *MSG_ReadCount;

		// Try specific offset where we found the clean string
		*MSG_ReadCount = afterCmdPos + 29;
		char* message = MSG_ReadString();

		if (message && message[0] && strlen(message) > 5) {
			// Check if it looks like a real string
			int printableCount = 0;
			int totalChars = 0;
			for (int i = 0; message[i] != '\0' && i < 100; i++) {
				totalChars++;
				if (message[i] >= 32 && message[i] <= 126) {
					printableCount++;
				}
			}

			if (totalChars > 0 && (printableCount * 100 / totalChars) >= 80) {
				g_Engine.Con_Printf("[DHUD] cmd=%d, offset=29: %s\n", cmd, message);

				// Check for math content
				bool hasNumbers = false;
				bool hasOperators = false;
				for (int i = 0; message[i] != '\0'; i++) {
					char c = message[i];
					if (c >= '0' && c <= '9') hasNumbers = true;
					if (c == '+' || c == '-' || c == '*' || c == '/' || c == '(' || c == ')' || c == '=') hasOperators = true;
				}

				if (hasNumbers && hasOperators) {
					g_Engine.Con_Printf("[MATH QUESTION] %s\n", message);

					// AUTO-EVALUATE the math question!
					evaluateMathQuestion(message);
				}
			}
		}
	}

	// Restore original read count
	*MSG_ReadCount = savedReadCount;

	// Call original function
	if (SVC_Director_Orig)
		SVC_Director_Orig();
}

// Install hook using MinHook
void InstallDirectorHook() {
	if (dhudHookInstalled) return;

	if (!InitializePointers()) {
		g_Engine.Con_Printf("[DHUD] Failed to initialize pointers!\n");
		return;
	}

	if (MH_Initialize() != MH_OK) {
		g_Engine.Con_Printf("[DHUD] MinHook initialization failed!\n");
		return;
	}

	if (MH_CreateHook((LPVOID)SVC_Director_Orig, (LPVOID)&SVC_Director_Hook, reinterpret_cast<void**>(&SVC_Director_Orig)) != MH_OK) {
		g_Engine.Con_Printf("[DHUD] MinHook CreateHook failed!\n");
		return;
	}

	if (MH_EnableHook(MH_ALL_HOOKS) != MH_OK) {
		g_Engine.Con_Printf("[DHUD] MinHook EnableHook failed!\n");
		return;
	}

	dhudHookInstalled = true;
	g_Engine.Con_Printf("mathbot enabled!\n");
}

// Exported function
extern "C" __declspec(dllexport) void StartDHUDCapture() {
	InstallDirectorHook();
}


void CClient::RegisterCmds() {
		reg_cmd("calc", true, calc, nullptr)
		reg_cmd("mathbot", true, InstallDirectorHook, nullptr);
}
