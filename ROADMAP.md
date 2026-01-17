# ann.os Development Roadmap

> A step-by-step guide to building your operating system from scratch.

---

## 📍 Current Status: Phase 1 - Bootloader ✅

---

## Phase 1: Bootloader (Week 1-2) ✅
*Get something running on bare metal*

- [x] Set up development environment
- [x] Create project structure
- [x] Write basic bootloader (boot.asm)
- [x] Display text on screen
- [ ] Install NASM assembler
- [ ] Test in VirtualBox

**Skills learned:** x86 assembly basics, BIOS interrupts, boot process

---

## Phase 2: Protected Mode (Week 3-4)
*Escape 16-bit limitations*

- [ ] Understand Real Mode vs Protected Mode
- [ ] Set up Global Descriptor Table (GDT)
- [ ] Switch CPU to 32-bit Protected Mode
- [ ] Set up basic interrupt handling (IDT)
- [ ] Create a second-stage bootloader

**Milestone:** OS running in 32-bit mode with interrupts

**Key files to create:**
```
src/boot/
├── boot.asm          (stage 1 - loads stage 2)
├── stage2.asm        (sets up protected mode)
└── gdt.asm           (GDT definitions)
```

---

## Phase 3: Kernel Foundation (Week 5-8)
*Start writing in C++*

- [ ] Set up cross-compiler (i686-elf-g++)
- [ ] Configure C++ freestanding environment
  - [ ] Disable exceptions (-fno-exceptions)
  - [ ] Disable RTTI (-fno-rtti)
  - [ ] Implement global constructors
- [ ] Create kernel entry point
- [ ] Implement C++ runtime support
  - [ ] operator new/delete
  - [ ] Pure virtual function handler
- [ ] Link bootloader to kernel
- [ ] Implement screen driver (VGA text mode)
  - [ ] VGA class with clear, print, scroll
- [ ] Implement keyboard driver
  - [ ] Handle keyboard interrupts
  - [ ] Scancode to ASCII conversion
  - [ ] Basic input buffer

**Milestone:** Kernel boots, can display text and read keyboard

**Key files to create:**
```
src/kernel/
├── kernel.cpp        (kernel entry point)
├── kernel.hpp
├── cxxabi.cpp        (C++ runtime support)
src/drivers/
├── vga.cpp           (VGA text driver class)
├── vga.hpp
├── keyboard.cpp      (PS/2 keyboard driver)
├── keyboard.hpp
src/lib/
├── types.hpp         (uint8_t, size_t, etc.)
├── string.cpp        (custom string class)
├── string.hpp
```

---

## Phase 4: Memory Management (Week 9-12)
*Manage RAM properly*

- [ ] Detect available memory (BIOS memory map)
- [ ] Physical memory manager
  - [ ] Bitmap allocator
  - [ ] Allocate/free pages
- [ ] Virtual memory (Paging)
  - [ ] Set up page directory
  - [ ] Identity mapping
  - [ ] Page fault handler
- [ ] Kernel heap
  - [ ] kmalloc() implementation
  - [ ] kfree() implementation

**Milestone:** Dynamic memory allocation working

**Key files:**
```
src/memory/
├── pmm.c             (physical memory manager)
├── pmm.h
├── vmm.c             (virtual memory manager)
├── vmm.h
├── heap.c            (kernel heap)
├── heap.h
```

---

## Phase 5: Interrupts & Exceptions (Week 13-14)
*Handle hardware and CPU events*

- [ ] Programmable Interrupt Controller (PIC)
- [ ] Interrupt Service Routines (ISRs)
- [ ] Exception handlers (divide by zero, page fault, etc.)
- [ ] System timer (PIT)
- [ ] Improve keyboard driver with interrupts

**Milestone:** Proper interrupt handling, system timer ticking

**Key files:**
```
src/cpu/
├── idt.c             (Interrupt Descriptor Table)
├── idt.h
├── isr.c             (Interrupt Service Routines)
├── isr.h
├── pic.c             (PIC driver)
├── timer.c           (PIT driver)
```

---

## Phase 6: Multitasking (Week 15-18)
*Run multiple programs*

- [ ] Process structure
- [ ] Context switching
- [ ] Scheduler (round-robin)
- [ ] Kernel threads
- [ ] User mode (Ring 3)
- [ ] System calls

**Milestone:** Multiple processes running concurrently

**Key files:**
```
src/process/
├── process.c         (process management)
├── process.h
├── scheduler.c       (task scheduler)
├── scheduler.h
├── syscall.c         (system call handler)
├── syscall.h
```

---

## Phase 7: File System (Week 19-24)
*Persistent storage*

- [ ] ATA/IDE disk driver
- [ ] Read sectors from disk
- [ ] Implement FAT16/FAT32 (or custom FS)
  - [ ] Read directories
  - [ ] Read files
  - [ ] Write files
  - [ ] Create/delete files
- [ ] Virtual File System (VFS) layer

**Milestone:** Read/write files from disk

**Key files:**
```
src/drivers/
├── ata.c             (disk driver)
├── ata.h
src/fs/
├── vfs.c             (virtual file system)
├── vfs.h
├── fat.c             (FAT implementation)
├── fat.h
```

---

## Phase 8: User Space (Week 25-28)
*Run user programs*

- [ ] ELF executable loader
- [ ] User space memory layout
- [ ] Standard C library (basic)
  - [ ] printf, scanf
  - [ ] malloc, free
  - [ ] string functions
- [ ] Shell program

**Milestone:** Boot into a shell, run user programs

**Key files:**
```
src/exec/
├── elf.c             (ELF loader)
├── elf.h
userspace/
├── libc/             (C library)
├── shell/            (shell program)
```

---

## Phase 9: Advanced Features (Ongoing)
*Make it useful*

- [ ] Graphics mode (VESA/VBE)
- [ ] Mouse driver
- [ ] Networking (RTL8139, E1000)
- [ ] TCP/IP stack
- [ ] Window manager
- [ ] More drivers
- [ ] Port existing software

---

## 📚 Resources

### Essential Reading
- [OSDev Wiki](https://wiki.osdev.org) - The bible of OS development
- [Intel x86 Manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
- [Brokenthorn OS Tutorial](http://www.brokenthorn.com/Resources/)
- [James Molloy's Tutorial](http://www.jamesmolloy.co.uk/tutorial_html/)

### Books
- "Operating Systems: Three Easy Pieces" (free online)
- "Modern Operating Systems" by Tanenbaum
- "The Little Book About OS Development"

### Tools
- NASM - Assembler
- GCC Cross-Compiler (i686-elf-gcc)
- QEMU/VirtualBox - Testing
- GDB - Debugging

---

## 🎯 Tips for Success

1. **Test frequently** - After every change, build and test
2. **Use version control** - Commit after each working feature
3. **Debug with QEMU** - It has better debugging than VirtualBox
4. **Read the OSDev Wiki** - Almost every question is answered there
5. **Start simple** - Get each feature working before optimizing
6. **Keep a log** - Document what you learn and problems you solve

---

## 📅 Estimated Timeline

| Phase | Duration | Cumulative |
|-------|----------|------------|
| 1. Bootloader | 2 weeks | 2 weeks |
| 2. Protected Mode | 2 weeks | 1 month |
| 3. Kernel Foundation | 4 weeks | 2 months |
| 4. Memory Management | 4 weeks | 3 months |
| 5. Interrupts | 2 weeks | 3.5 months |
| 6. Multitasking | 4 weeks | 4.5 months |
| 7. File System | 6 weeks | 6 months |
| 8. User Space | 4 weeks | 7 months |

**Total: ~7 months to a basic usable OS**

*Note: Times are estimates for learning + implementing. May vary based on experience.*

---

Good luck building **ann.os**! 🚀
